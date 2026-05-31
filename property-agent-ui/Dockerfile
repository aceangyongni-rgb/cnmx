# ---------- Frontend Dockerfile ----------
FROM node:22-slim

WORKDIR /app

COPY property-agent-ui/package*.json ./

RUN npm ci

COPY property-agent-ui/ .

EXPOSE 5173

# vite dev runs the full plugin chain including @lovable.dev/vite-tanstack-config
CMD ["npx", "vite", "dev", "--host", "0.0.0.0", "--port", "5173"]
