FROM node:24-bookworm-slim AS frontend-build
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

FROM node:24-bookworm-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends python3 make g++ && rm -rf /var/lib/apt/lists/*
COPY package*.json ./
RUN npm ci --omit=dev
COPY server.js ./
COPY --from=frontend-build /app/frontend/dist ./frontend/dist
ENV PORT=3000 DB_PATH=/data/notes.db
VOLUME /data
EXPOSE 3000
CMD ["node", "server.js"]