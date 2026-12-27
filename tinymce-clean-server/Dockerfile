# syntax=docker/dockerfile:1
# Zotero note HTML sanitiser (https://github.com/zotero/tinymce-clean-server).
# The dataserver posts every note to it; it is required.
FROM node:22-alpine

ARG TINYMCE_CLEAN_REPO=https://github.com/zotero/tinymce-clean-server.git
# Branch, tag or full commit SHA. Pinned to the only commit upstream has had since 2017.
ARG TINYMCE_CLEAN_REF=5be2a0d367133b728872bee9975beed1c9e74898

RUN apk upgrade --no-cache && apk add --no-cache git
WORKDIR /usr/src/app
RUN git init -q . \
    && git remote add origin "$TINYMCE_CLEAN_REPO" \
    && git fetch -q --depth 1 origin "$TINYMCE_CLEAN_REF" \
    && git checkout -q FETCH_HEAD \
    && rm -rf .git
# Upstream ships no lockfile. This one fixes the dependency tree for the pinned
# commit, so npm ci fails loudly if TINYMCE_CLEAN_REF changes without it.
COPY package-lock.json ./
RUN npm ci --omit=dev \
    && chown -R node:node /usr/src/app
# The runtime is plain node. npm is only needed to install and carries its own advisories.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

USER node
EXPOSE 16342
ENV TINYMCE_CLEAN_HOST=0.0.0.0 TINYMCE_CLEAN_PORT=16342
CMD ["node", "server.js"]
