# Code

All code, HTML, images, media, and supporting files live in this
repository:

https://github.com/marimbel/fitted

The repo is split into `frontend/` and `backend/`, reorganized partway
through the project once the group decided to keep both halves in one
place rather than split across two repos:

```
fitted/
├── frontend/              # React SPA (App/Login) + Project 1's
│   ├── src/                 traditional HTML/CSS/JS pages, built with Vite
│   ├── public/
│   ├── index.html, about.html, contact.html, architecture.html,
│   │   app.html, login.html
│   └── vite.config.js, package.json
├── backend/               # Express API: routes, services, agents
│   ├── routes/, services/, agents/, middleware/, config/, data/
│   ├── scripts/            (npm run embed-products -- warms the
│   │                        StyleScout catalog-embeddings cache)
│   └── tests/              (automated tests, no live credentials needed)
├── adk/                   # the agent pipeline built with Google ADK (@google/adk)
├── scripts/               # photo pipeline + analytics report figures
├── docs/                  # screenshot guide, Analytics&Logging report source
├── Dockerfile             # multi-stage build: builds frontend/,
│                            installs backend/, serves both from one
│                            Cloud Run service
├── DockerContainer/        # Project 1's original Apache-only image
│                            (kept for reference; unrelated to the
│                            Cloud Run deployment above)
├── wiki-pages/             # local drafts of these wiki pages
└── README.md               # setup, architecture, and run instructions
```

See the root `README.md` for exactly how to run the app locally and
how it's deployed; see this wiki's **Description** page for what each
major file does.
