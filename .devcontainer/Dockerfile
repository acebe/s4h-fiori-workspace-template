FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

ARG UI5_CLI_VERSION=^4
ARG FIORI_GENERATOR_VERSION=latest

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        git \
        curl \
        wget \
        unzip \
        jq \
        ca-certificates \
        openssh-client \
        less \
        vim \
    && rm -rf /var/lib/apt/lists/*

# Optional custom CA certificates.
# Place PEM encoded .crt files under .devcontainer/certs if your organization uses
# SSL inspection, a corporate proxy, or an internal certificate authority.
COPY certs/ /tmp/devcontainer-certs/

RUN set -eux; \
    mkdir -p /usr/local/share/ca-certificates/custom; \
    if find /tmp/devcontainer-certs -type f -name "*.crt" -print -quit | grep -q .; then \
      find /tmp/devcontainer-certs -type f -name "*.crt" \
        -exec cp {} /usr/local/share/ca-certificates/custom/ \; ; \
      update-ca-certificates; \
    else \
      echo "No custom CA certificates provided."; \
    fi; \
    rm -rf /tmp/devcontainer-certs

ENV NPM_CONFIG_PREFIX=/home/node/.npm-global
ENV PATH=/home/node/.npm-global/bin:${PATH}

RUN mkdir -p /home/node/.npm-global \
    && chown -R node:node /home/node/.npm-global /home/node/.npm

USER node

RUN npm install --global \
      @ui5/cli@${UI5_CLI_VERSION} \
      yo \
      @sap/generator-fiori@${FIORI_GENERATOR_VERSION} \
    && npm cache clean --force

WORKDIR /workspaces
