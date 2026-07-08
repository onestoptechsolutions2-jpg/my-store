FROM node:20-alpine AS base

# --- Prune stage: isolate only what @dtc/backend needs ---
FROM base AS pruner
RUN npm install -g turbo
WORKDIR /app
COPY . .
RUN turbo prune @dtc/backend --docker

# --- Install stage ---
FROM base AS installer
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY --from=pruner /app/out/json/ .
RUN npm install

COPY --from=pruner /app/out/full/ .
RUN npx turbo run build --filter=@dtc/backend

# --- Runner stage ---
FROM base AS runner
WORKDIR /app
COPY --from=installer /app .
WORKDIR /app/apps/backend

EXPOSE 9000
CMD ["npm", "run", "start"]