
FROM node:22-bookworm-slim

WORKDIR /app

COPY server/package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node server/ ./

ENV NODE_ENV=production
ENV PORT=5000

EXPOSE 5000

RUN mkdir -p /temp && chown node:node /temp

USER node

CMD ["npm", "start"]
