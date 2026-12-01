# My Notes

Vue 3 + Vite + Tailwind CSS frontend with an Express and SQLite API.

## Run locally

```bash
npm install
npm --prefix frontend install
npm run build
npm start
```

Open http://localhost:3001.

For frontend development, run `npm start` in one terminal and `npm run dev` in
another. Vite serves the UI and proxies `/api` requests to Express.

## Run with Docker

```bash
docker compose up --build
```

Open http://localhost:3000. Notes are stored in SQLite at `data/notes.db`
locally and in `/data/notes.db` when running with Docker.
