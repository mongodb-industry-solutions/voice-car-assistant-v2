# Next.js cockpit UI — standalone output, served on :8080
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
# Drop the npm cache in the same layer. It is dead weight in a builder stage that
# gets discarded anyway, and it inflates the kaniko snapshot — and so the build
# pod's ephemeral-storage use, which Drone's k8s runner cannot cap per step.
RUN npm install && npm cache clean --force
COPY . .
# The build runs inside the kaniko pod, sharing one memory limit with kaniko's
# filesystem snapshots. Cap the heap so Node collects instead of growing until the
# kernel OOM-kills the whole pod (which surfaces only as "pod is terminated").
ENV NODE_OPTIONS=--max-old-space-size=3072
# No telemetry call during the build; the CI pod has no reason to reach out.
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=8080
# Standalone bundle (server.js + minimal node_modules), static assets, and public/.
# Files are owned by the built-in non-root `node` user (uid 1000) so the server
# does not run as root.
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/.next/standalone ./
COPY --from=builder --chown=node:node /app/.next/static ./.next/static

USER node

EXPOSE 8080
# The chart health probe hits "/", which Next serves.
CMD ["node", "server.js"]
