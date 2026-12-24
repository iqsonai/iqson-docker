# IQ Son Coder for the terminal. https://www.npmjs.com/package/iqson-coder
FROM node:22-alpine
ARG IQSON_CODER_VERSION=1.0.10
LABEL org.opencontainers.image.title="IQ Son Coder CLI" \
      org.opencontainers.image.description="IQ Son Coder: an AI coding agent for the terminal." \
      org.opencontainers.image.url="https://iqson.ai/developer" \
      org.opencontainers.image.source="https://github.com/iqsonai/iqson-docker" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.version="${IQSON_CODER_VERSION}"
RUN apk add --no-cache git ripgrep bash && npm install -g --omit=dev iqson-coder@${IQSON_CODER_VERSION} && npm cache clean --force
USER node
WORKDIR /work
ENTRYPOINT ["iqson"]
