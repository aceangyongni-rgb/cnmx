# ---------- Backend Dockerfile ----------
FROM python:3.11-slim

# All system deps Playwright/Chromium actually needs on Debian slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl wget ca-certificates \
    # Chromium runtime libs
    libglib2.0-0 libnss3 libnspr4 libdbus-1-3 \
    libatk1.0-0 libatk-bridge2.0-0 libcups2 libdrm2 \
    libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 \
    libxrandr2 libgbm1 libasound2 libpango-1.0-0 \
    libpangocairo-1.0-0 libx11-6 libx11-xcb1 libxcb1 \
    libxext6 libxshmfence1 libgtk-3-0 \
    # Font packages (correct names for current Debian)
    fonts-liberation fonts-unifont \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Install Chromium WITHOUT --with-deps (we already handled deps above)
RUN playwright install chromium

COPY backend/ ./backend/

WORKDIR /app/backend

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
