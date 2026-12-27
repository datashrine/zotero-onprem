# syntax=docker/dockerfile:1
# Zotero stream server (https://github.com/zotero/stream-server): WebSocket
# push notifications for instant sync and the browser-login handshake.
FROM node:22-alpine

ARG STREAM_SERVER_REPO=https://github.com/zotero/stream-server.git
# Branch, tag or full commit SHA. Pinned to the 2026-12-14 head of master.
ARG STREAM_SERVER_REF=1d2b9b7366bd99e29ced875f93da88f6677cf882

RUN apk upgrade --no-cache && apk add --no-cache git
WORKDIR /usr/src/app
RUN git init -q . \
    && git remote add origin "$STREAM_SERVER_REPO" \
    && git fetch -q --depth 1 origin "$STREAM_SERVER_REF" \
    && git checkout -q FETCH_HEAD \
    && npm ci --omit=dev \
    && rm -rf .git \
    && chown -R node:node /usr/src/app
# The runtime is plain node. npm is only needed to install and carries its own advisories.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

USER node
EXPOSE 8080
# Configuration via NODE_CONFIG (JSON), see docker-compose.yml
CMD ["node", "index.js"]
