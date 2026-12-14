# https://contributors.home-assistant.io/apps/guides/dockerfile/
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.23
FROM ${BUILD_FROM}

# Commit do repositório do programa que esta versão do app instala.
# Para atualizar: troque o commit, suba "version" no config.yaml e registre no CHANGELOG.
ARG APP_REPO=https://github.com/diogocaseca/controle-financeiro
ARG APP_COMMIT=ee52d041856decee90dce16b500f596a8796bc27

RUN \
    apk add --no-cache python3 tzdata \
    && python3 -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir "${APP_REPO}/archive/${APP_COMMIT}.tar.gz"

COPY rootfs /

# io.hass.* são adicionados pelo builder no GitHub Actions.
LABEL \
    org.opencontainers.image.title="Home Assistant App: Controle Financeiro" \
    org.opencontainers.image.description="Controle financeiro pessoal — contas fixas, cartão, parcelados e dívidas." \
    org.opencontainers.image.source="https://github.com/diogocaseca/controle-financeiro-ha" \
    org.opencontainers.image.licenses="MIT"
