# ── Stage 1: instalación de dependencias ──────────────────────
FROM node:18-alpine AS deps
WORKDIR /app

# Solo copiamos package.json para aprovechar cache de capas
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# ── Stage 2: imagen de producción (mínimo privilegio) ─────────
FROM node:18-alpine AS runner

# Crear usuario sin privilegios root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

# Copiar dependencias desde stage anterior (no instala devDependencies)
COPY --from=deps /app/node_modules ./node_modules

# Copiar código fuente
COPY . .

# Asignar propietario al usuario sin privilegios
RUN chown -R appuser:appgroup /app

# Cambiar a usuario sin privilegios
USER appuser

# Puerto expuesto por el servidor Express
EXPOSE 3000

# Comando de inicio
CMD ["node", "server.js"]
