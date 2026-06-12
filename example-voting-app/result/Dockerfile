# ============================================
# Stage 1: Build - Installation des dépendances
# ============================================
FROM node:18-slim AS build

WORKDIR /usr/local/app

# Copie les fichiers de dépendances
COPY package*.json ./

# Installe les dépendances
RUN npm ci && npm cache clean --force

# ============================================
# Stage 2: Production - Image finale légère
# ============================================
FROM node:18-slim AS final

# Installe curl pour le healthcheck et tini pour le signal handling
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl tini && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local/app

# Copie les node_modules depuis le stage build
COPY --from=build /usr/local/app/node_modules ./node_modules

# Copie le code source
COPY . .

ENV PORT=80
EXPOSE 80

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.js"]
