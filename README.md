# PISIO

A distributed multimedia processing platform. Users upload videos or scanned documents through a web UI. The API hands each job to a queue, and dedicated workers process it in the background: resizing video, extracting audio, building thumbnail collages, or running OCR. Progress streams back to the browser in real time, and results can be downloaded one at a time or as a ZIP.

## Features

- **Video resize**: re-encode to 1080p, 720p, 480p, 360p or 144p (H.264)
- **Audio extraction**: pull the audio track out of a video as MP3
- **Thumbnail collage**: a 3×3 grid of frames sampled from the video
- **Document OCR**: up to 10 images in, a searchable PDF and an animated GIF preview out
- **Live progress** over Socket.IO, driven by MongoDB change streams
- **Abort** a running job; the worker kills its ffmpeg/tesseract process
- **Job history** per user, with pagination and tracking of downloaded files
- **Authentication** with email/password or Google OAuth

## Architecture

```
                ┌────────────┐   HTTP + Socket.IO   ┌──────────────┐
   Browser ───▶ │  Frontend  │ ───────────────────▶ │     API      │
                │ SvelteKit  │ ◀─── job-update ──── │  Express 5   │
                └────────────┘                      └──────┬───────┘
                                                           │
                    ┌──────────────────────┬───────────────┼──────────────────┐
                    ▼                      ▼               ▼                  │
              ┌──────────┐          ┌────────────┐   ┌──────────┐             │
              │  MinIO   │          │  RabbitMQ  │   │ MongoDB  │ change      │
              │ (files)  │          │  (queues)  │   │ (jobs,   │ stream ─────┘
              └────▲─────┘          └─────┬──────┘   │  users)  │
                   │                      │          └────▲─────┘
                   │      ┌───────────────┼───────────┐   │
                   │      ▼        ▼      ▼     ▼     │   │
                   └── worker-  worker- worker- worker-  ──┘
                       thumbnails audio  resize  ocr
```

How a job moves through the system:

1. The frontend uploads the file(s) to the API (`/upload/video` or `/upload/docs`).
2. The API stores the originals in the MinIO bucket `multimedia`, creates a `Job` document in MongoDB, and publishes a message to the `multimedia_exchange` direct exchange.
3. The routing key sends the message to one of four durable queues. Each queue has its own worker container (`prefetch(1)`, one job at a time per worker).
4. The worker downloads the inputs (0–20%), processes them (20–80%), uploads the results to `results/` in MinIO (80–100%), deletes the originals, and marks the job `COMPLETED`.
5. Workers write progress to MongoDB. The API watches the `jobs` collection through a change stream and pushes `job-update` events to the Socket.IO room for that job.
6. An abort request is broadcast on the `control_exchange` fanout exchange. The worker currently running that job kills its child process.

| Job type           | Routing key    | Queue              | Tooling              | Output                     |
|--------------------|----------------|--------------------|----------------------|----------------------------|
| `VIDEO_RESIZE`     | `video.resize` | `video_resize`     | ffmpeg (libx264)     | `<jobId>_<height>.mp4`     |
| `AUDIO_EXTRACT`    | `video.audio`  | `audio_extract`    | ffmpeg (libmp3lame)  | `<jobId>_audio.mp3`        |
| `VIDEO_THUMBNAILS` | `video.thumb`  | `video_thumbnails` | ffmpeg               | `<jobId>_collage.jpg`      |
| `OCR_DOCUMENT`     | `doc.ocr`      | `ocr_document`     | tesseract, ImageMagick | `<jobId>_ocr.pdf`, `<jobId>_thumb.gif` |

## Tech stack

| Layer          | Technology |
|----------------|------------|
| Frontend       | SvelteKit 2, Svelte 5 (runes), Tailwind CSS 4, shadcn-svelte / bits-ui, socket.io-client, `adapter-node` |
| API            | Node 20, Express 5, Passport (local + Google OAuth 2.0), express-session, Multer, Socket.IO, Archiver |
| Workers        | Node 20, fluent-ffmpeg, tesseract-ocr, ImageMagick |
| Infrastructure | MongoDB 5 (replica set), RabbitMQ 3, MinIO, Docker Compose |

## Repository layout

```
.
├── api/                      # Express API, auth, uploads, downloads, Socket.IO
│   ├── index.js
│   └── models/               # Job, User (Mongoose)
├── worker/                   # Generic queue consumer
│   ├── index.js              # Queue/control wiring, download → process → upload
│   ├── processor.js          # One processor per job type
│   └── models/Job.js
├── frontend/PISIOFront/      # SvelteKit app
│   └── src/
│       ├── lib/              # api.js, socket.js, auth store, UI components
│       └── routes/           # / (upload), /history, /auth/login, /auth/register
├── docker-compose.yml        # MinIO, MongoDB, mongo-express, RabbitMQ, API, frontend
├── docker-compose-workers.yml# The four worker services
└── .env.example
```

## Getting started

### Prerequisites

- Docker with the Compose plugin
- A Google Cloud OAuth client, if you want Google sign-in

### 1. Configure the environment

```sh
cp .env.example .env
```

Edit `.env`:

| Variable               | Description |
|------------------------|-------------|
| `PORT`                 | API port (default `5000`) |
| `MONGO_URI`            | Must include `?replicaSet=rs0`; change streams need a replica set |
| `MINIO_ENDPOINT` / `MINIO_PORT` | MinIO host and port. Compose overrides the endpoint to `minio` for the API container |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | Must match `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` in `docker-compose.yml` |
| `RABBITMQ_URL`         | e.g. `amqp://rabbitmq` |
| `SESSION_SECRET`       | Long random string used to sign session cookies |
| `FRONTEND_URL`         | Public URL of the frontend; used for CORS, the SvelteKit `ORIGIN`, and the post-login redirect |
| `VITE_API_URL`         | Public URL of the API as the browser sees it. Baked into the frontend at build time |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | OAuth credentials |
| `GOOGLE_CALLBACK_URL`  | `<API URL>/auth/google/callback`; must be listed as an authorized redirect URI in Google Cloud Console |

For local development, use `http://localhost:3000` and `http://localhost:5000` for the URLs. For remote access (for example a Raspberry Pi reached over Tailscale), use the machine's address instead.

### 2. Start the infrastructure, API and frontend

```sh
docker compose up -d --build
```

### 3. Initialize the MongoDB replica set (first run only)

MongoDB starts with `--replSet rs0`, but the replica set has to be initiated once:

```sh
docker compose exec mongodb mongosh --eval 'rs.initiate({_id: "rs0", members: [{_id: 0, host: "mongodb:27017"}]})'
```

The API reconnects to MongoDB on its own, so there's no need to restart it.

### 4. Start the workers

```sh
docker compose -f docker-compose.yml -f docker-compose-workers.yml up -d --build
```

To scale a busy queue, add more replicas of its worker:

```sh
docker compose -f docker-compose.yml -f docker-compose-workers.yml up -d --scale worker-resize=3
```

### 5. Open the app

| Service             | URL |
|---------------------|-----|
| Frontend            | http://localhost:3000 |
| API health check    | http://localhost:5000/health |
| RabbitMQ management | http://localhost:15672 |
| MinIO console       | http://localhost:9001 |
| mongo-express       | http://localhost:8081 |

The admin consoles log in with the credentials set in `docker-compose.yml`. Change them before you expose any of these ports outside your machine.

## API reference

Session cookie authentication: send requests with `credentials: 'include'`.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET`  | `/health` | – | Liveness check |
| `POST` | `/auth/register` | – | `{ email, password, displayName }` |
| `POST` | `/auth/login` | – | `{ email, password }`, starts a session |
| `POST` | `/auth/logout` | – | Ends the session |
| `GET`  | `/auth/status` | – | `{ loggedIn, user? }` |
| `GET`  | `/auth/google` | – | Starts the Google OAuth flow |
| `GET`  | `/auth/google/callback` | – | OAuth callback; redirects to `FRONTEND_URL` |
| `POST` | `/upload/video` | ✔ | multipart: `file`, `type` (`VIDEO_RESIZE` \| `AUDIO_EXTRACT` \| `VIDEO_THUMBNAILS`), optional `resolution` |
| `POST` | `/upload/docs` | ✔ | multipart: up to 10 `file` images → `OCR_DOCUMENT` job |
| `POST` | `/jobs/abort/:jobId` | – | Marks the job `ABORTED` and signals the workers |
| `GET`  | `/download/:jobId?fileUrl=<key>` | – | Streams one result file |
| `GET`  | `/download-all/:jobId` | – | Streams all results as a ZIP |
| `GET`  | `/api/jobs/history?page=&limit=` | session | Paginated jobs for the current user |

Uploads return `{ status, message, jobId }`.

### Socket.IO

```js
socket.emit('join-job', jobId)
socket.on('job-update', ({ jobId, progress, status, outputUrls, error }) => { … })
```

When a client joins a room, it gets the job's current state right away, then an update every time progress or status changes.

Job status values: `PENDING` → `PROCESSING` → `COMPLETED` | `FAILED` | `ABORTED`.

## Local development without Docker

Start the infrastructure in Docker (`docker compose up -d minio mongodb rabbitmq`), then run each Node service on the host:

```sh
# API
cd api && npm install && npx nodemon index.js

# Worker (needs ffmpeg, tesseract and ImageMagick installed locally)
cd worker && npm install
MONGO_URI='mongodb://localhost:27017/multimedia_db?replicaSet=rs0&directConnection=true' \
RABBITMQ_URL='amqp://<user>:<password>@localhost:5672' \
MINIO_ENDPOINT=localhost QUEUE_NAME=video_resize node index.js

# Frontend
cd frontend/PISIOFront && npm install && npm run dev -- --port 3000
```

The API reads `.env` from its working directory, so copy it to `api/.env` and point it at `localhost` for MongoDB, RabbitMQ and MinIO. Add `&directConnection=true` to `MONGO_URI`, because the replica set member is advertised as `mongodb:27017`.
