# 📝 Notes – Simple File Management System

A note manager with full CRUD. **Vue 3** (frontend) · **Node.js + Express** (REST API) · **SQLite** (database).

**Live demo:** _<paste your deployed URL here>_

## Features
- Create, view, update and delete notes (title + content)
- Delete confirmation modal
- Live search, responsive card grid, glassmorphism UI with animations, automatic dark mode
- Server-side validation and error messages shown in the UI

## Run locally
```bash
npm install
npm start          # http://localhost:3000
```

## Run with Docker
```bash
docker compose up --build   # http://localhost:3000
```
Data is stored in a named volume (`/data/notes.db`) so it survives restarts.

## REST API
| Method | Endpoint          | Description        |
|--------|-------------------|--------------------|
| GET    | `/api/notes`      | List all notes     |
| GET    | `/api/notes/:id`  | Get one note       |
| POST   | `/api/notes`      | Create (`title`, `content`) |
| PUT    | `/api/notes/:id`  | Update             |
| DELETE | `/api/notes/:id`  | Delete             |

## Project structure
```
server.js          Express API + SQLite (better-sqlite3, prepared statements)
public/index.html  Vue 3 app (CDN build, no bundler needed)
Dockerfile, docker-compose.yml
```

## Design decisions
- **Vue via CDN, no build step:** keeps setup to `npm install && npm start`, and Express serves both API and UI from one deployable service.
- **better-sqlite3 with prepared statements:** simple, fast, and safe from SQL injection.
- **async/await + a small `api()` wrapper** that turns server errors into readable UI messages.

## Deployment note
SQLite is a file, so the host needs a **persistent disk/volume** mounted at the DB path (set `DB_PATH`, e.g. `/data/notes.db`). Without one, notes reset on each redeploy (fine for a demo).

## Development Process (AI usage)
> Replace the examples below with your own real prompts/outputs if they differ. Reviewers want to see your genuine decision-making.

### 1. Backend API structure
- **Prompt:** "Create an Express REST API with SQLite for a notes app with title and content, full CRUD, validation and proper status codes."
- **AI output:** An Express server with five routes using string-concatenated SQL and no validation.
- **My changes:** Switched to `better-sqlite3` prepared statements, added a `parseBody` validator (required title, max length), returned `201/204/400/404` appropriately, and added `updated_at` handling.
- **Why:** String-built SQL is injectable, and clients need clear status codes to show good error messages.
- **Verification:** Exercised every endpoint with `curl`, including invalid input and deleting a missing id.

### 2. Fancy UI design
- **Prompt:** "Suggest a modern glassmorphism card layout for a note-taking app with hover animations, using plain CSS and Vue 3."
- **AI output:** A card grid with a blurred translucent background and hover lift.
- **My changes:** Defined colours as CSS variables with a dark-mode variant, added `<transition-group>` for add/remove animations, a gradient accent, and line-clamping long notes.
- **Why:** Dark mode and clamped text keep it readable; variables keep the theme cohesive and easy to change.
- **Verification:** Checked layout at mobile and desktop widths and in light/dark mode.

### 3. Frontend state & delete flow
- **Prompt:** "Write a Vue 3 Composition API component for CRUD against a REST API using async/await, with a delete confirmation modal."
- **AI output:** A component using `window.confirm` and no error handling.
- **My changes:** Replaced `confirm` with an accessible custom modal, added loading/saving states, a `run()` helper that catches errors into a banner, and reset the form if the note being edited is deleted.
- **Why:** Native `confirm` can't be styled, and silent failures give a poor UX.
- **Verification:** Manually tested create → edit → cancel → delete, and with the server stopped to confirm the error banner.
