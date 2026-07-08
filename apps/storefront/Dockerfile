FROM node:20-alpine AS base

FROM base AS pruner
RUN npm install -g turbo
WORKDIR /app
COPY . .
RUN turbo prune @dtc/storefront --docker

FROM base AS installer
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY --from=pruner /app/out/json/ .
RUN npm install

COPY --from=pruner /app/out/full/ .
RUN npx turbo run build --filter=@dtc/storefront

FROM base AS runner
WORKDIR /app
COPY --from=installer /app .
WORKDIR /app/apps/storefront

EXPOSE 8000
CMD ["npm", "run", "start"]