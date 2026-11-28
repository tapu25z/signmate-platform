# SignMate

A Vietnamese sign language learning and translation platform. This repository brings the web client and its three supporting services into one workspace so they can be developed and run together.

> **Project status:** starter workspace assembled from the upstream projects listed in [SOURCES.md](SOURCES.md). The end-to-end product still needs integration work and your own features before it is ready to present as a finished portfolio project.

## Architecture

| Component | Location | Stack | Purpose |
| --- | --- | --- | --- |
| Web client | [`apps/web`](apps/web) | React, Vite, Tailwind CSS | Lessons, practice, translation, and peer features |
| Core API | [`services/backend`](services/backend) | Java 17, Spring Boot, PostgreSQL | Accounts, lessons, and learning progress |
| Practice evaluator | [`services/handsign`](services/handsign) | Python, FastAPI, video/landmark models | Sign practice evaluation and feedback |
| Sign translator | [`services/translator`](services/translator) | Python, FastAPI, ML models | Speech/text to sign video and sign video to text |

## Getting started

Each service currently retains its own setup guide and configuration. Start with the component README:

- [Web client setup](apps/web/README.md)
- [Core API setup](services/backend/README.md)
- [Practice evaluator setup](services/handsign/README.md)
- [Sign translator setup](services/translator/README.md)

Copy each `.env.example` to a local `.env` where required, and use credentials and API keys that you own. Never commit secrets. Each service may have separate Python or Java requirements; use its setup instructions.

## Planned integration work

- Agree on API contracts and environment-based service URLs.
- Add a single local development workflow and health checks.
- Connect the client flows to the APIs and document model/data requirements.
- Add end-to-end deployment instructions, screenshots, and a demo.

## Sources and licensing

This is a combined workspace, not an official fork or an endorsement by the upstream authors. See [SOURCES.md](SOURCES.md) for original repositories and license notes. The upstream licenses and attributions remain with their respective components; this repository does not apply one new license to all included code.
