FROM debian:bookworm-slim

ARG QUARTO_VERSION="1.6.42"

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    chromium \
    curl \
    gdebi-core \
    git \
    graphviz \
    imagemagick \
    librsvg2-bin \
    nodejs \
    npm \
    openssh-client \
    poppler-utils \
    && HOST="github" \
    && TLD="com" \
    && ORG="quarto-dev" \
    && REPO="quarto-cli" \
    && DEB="quarto-${QUARTO_VERSION}-linux-amd64.deb" \
    && curl -LO "https://${HOST}.${TLD}/${ORG}/${REPO}/releases/download/v${QUARTO_VERSION}/${DEB}" \
    && gdebi -n "${DEB}" \
    && rm -f "${DEB}" \
    && PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true npm install -g decktape \
    && apt-get purge -y gdebi-core \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*