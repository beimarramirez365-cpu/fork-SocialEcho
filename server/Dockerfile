FROM node:20-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    make \
    g++ \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY package*.json ./

RUN npm ci --omit=dev

COPY app.js admin_tool.sh ./
COPY config ./config
COPY controllers ./controllers
COPY data ./data
COPY middlewares ./middlewares
COPY models ./models
COPY routes ./routes
COPY scripts ./scripts
COPY services ./services
COPY utils ./utils

RUN mkdir -p assets/userFiles assets/userAvatars

EXPOSE 4000

CMD ["node", "app.js"]
