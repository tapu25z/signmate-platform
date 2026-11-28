# SignMate

**Learn Vietnamese Sign Language, practice with instant feedback, and communicate with more confidence.**

SignMate is a Vietnamese Sign Language (VSL) learning and translation platform. This repository brings the web client and three supporting services into one workspace for full-stack development.

> **Project status:** This is a starter workspace assembled from existing projects. Service integration, product flows, and portfolio-specific improvements are in progress. See [SOURCES.md](SOURCES.md) for provenance and license notes.

## What SignMate does

- **Learn VSL:** browse sign vocabulary and follow structured lessons and learning paths.
- **Practice signs:** use camera-based hand tracking and receive feedback on recorded gestures.
- **Translate:** explore text or speech to sign-video output and sign-video to text workflows.
- **Connect with people:** practice through a sign-focused peer video-call experience.
- **Track progress:** support accounts, lesson progress, and learning activity.

These capabilities are split across the existing client and service projects. They may require local models, database configuration, API credentials, and separate setup steps; see each component guide below.

## Architecture

```mermaid
flowchart LR
  Learner[ Learner ] --> Web[React + Vite web client]
  Web --> Core[Spring Boot API<br/>accounts, lessons, progress]
  Web --> Practice[FastAPI practice evaluator<br/>video and landmark feedback]
  Web --> Translate[FastAPI VSL translator<br/>speech, text, and video]
```

| Component | Directory | Main technologies | Local port |
| --- | --- | --- | --- |
| Web client | [`apps/web`](apps/web) | React, Vite, Tailwind CSS | `5173` |
| Core API | [`services/backend`](services/backend) | Java 17, Spring Boot, PostgreSQL | `8080` |
| Practice evaluator | [`services/handsign`](services/handsign) | Python, FastAPI, MediaPipe, video models | `8001` |
| VSL translator | [`services/translator`](services/translator) | Python, FastAPI, speech and video models | `8000` |

## Run the web client

Requirements: Node.js 22.13+ or 24+ and npm.

```bash
cd apps/web
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). This starts the web client only. To use API-backed or ML-powered flows, configure and start the related services using their individual guides:

- [Web client setup](apps/web/README.md)
- [Core API setup](services/backend/README.md)
- [Practice evaluator setup](services/handsign/README.md)
- [VSL translator setup](services/translator/README.md)

Use your own local environment values and credentials. Copy `.env.example` files when a service requires them, and never commit real secrets.

## Repository layout

```text
apps/web/                 React web client
services/backend/         Spring Boot application API
services/handsign/        Camera practice and sign evaluation
services/translator/      Speech/text/video translation APIs
SOURCES.md                Upstream repositories, commits, and license notes
```

## Development focus

- Define stable API contracts and environment-based service URLs.
- Connect the main learning, practice, and translation flows end to end.
- Add a one-command local development workflow and health checks.
- Document model and data requirements, deployment, and a product demo.

## Sources and licensing

This is a combined workspace, not an official fork or endorsement by the upstream authors. Original component READMEs and license files are retained with their code. See [SOURCES.md](SOURCES.md) before redistributing or presenting upstream work as your own. No single top-level license is applied to all components.
