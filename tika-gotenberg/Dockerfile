# --------------------------------------------------------------
# Build arguments
# --------------------------------------------------------------
ARG BUILD_FROM=ghcr.io/hassio-addons/debian-base:9.2.0
ARG GOLANG_VERSION=1.27.5
ARG PDFCPU_VERSION=v0.16.4
ARG GOTENBERG_VERSION=v8.40.0
ARG TIKA_VERSION=3.4.0
ARG NOTO_COLOR_EMOJI_VERSION=main

# --------------------------------------------------------------
# PDFCPU build stage
# --------------------------------------------------------------
FROM golang:${GOLANG_VERSION} AS pdfcpu-builder
ARG PDFCPU_VERSION
ENV CGO_ENABLED=0
WORKDIR /build

RUN curl -fSL https://github.com/pdfcpu/pdfcpu/archive/refs/tags/${PDFCPU_VERSION}.tar.gz -o pdfcpu.tar.gz && \
    tar -xzf pdfcpu.tar.gz --strip-components=1 && rm pdfcpu.tar.gz && \
    go mod download && \
    go build -o /pdfcpu -ldflags "-s -w -X main.version=${PDFCPU_VERSION}" ./cmd/pdfcpu

# --------------------------------------------------------------
# Gotenberg build stage (v8 - API compatible with paperless-ngx)
# --------------------------------------------------------------
FROM golang:${GOLANG_VERSION} AS gotenberg-builder
ARG GOTENBERG_VERSION
ENV CGO_ENABLED=0
WORKDIR /build

RUN curl -fSL https://github.com/gotenberg/gotenberg/archive/refs/tags/${GOTENBERG_VERSION}.tar.gz -o gotenberg.tar.gz && \
    tar -xzf gotenberg.tar.gz --strip-components=1 && rm gotenberg.tar.gz && \
    go mod download && \
    go build -o /gotenberg -ldflags "-X github.com/gotenberg/gotenberg/v8/cmd.Version=${GOTENBERG_VERSION}" cmd/gotenberg/main.go

# --------------------------------------------------------------
# Tika fetch stage
# --------------------------------------------------------------
FROM debian:bookworm-slim AS tika-fetch
ARG TIKA_VERSION

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates && \
    curl -fSL "https://downloads.apache.org/tika/${TIKA_VERSION}/tika-server-standard-${TIKA_VERSION}.jar" -o /tika-server-standard.jar && \
    rm -rf /var/lib/apt/lists/*

# --------------------------------------------------------------
# Runtime stage - HA base image provides /init, bashio, s6-overlay
# --------------------------------------------------------------
FROM ${BUILD_FROM} AS runtime
ARG NOTO_COLOR_EMOJI_VERSION=main
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      ca-certificates curl default-jre-headless libreoffice qpdf \
      pdftk-java libimage-exiftool-perl fonts-dejavu fonts-dejavu-extra \
      fonts-liberation fonts-liberation2 fonts-noto-core fonts-noto-ui-core \
      fonts-noto-mono fonts-noto-cjk cabextract gnupg python3 fontconfig \
      chromium xz-utils && \
    rm -rf /var/lib/apt/lists/*

# Microsoft fonts
RUN curl -fSL -o /tmp/ttf-mscorefonts-installer_3.8.1_all.deb \
      http://httpredir.debian.org/debian/pool/contrib/m/msttcorefonts/ttf-mscorefonts-installer_3.8.1_all.deb && \
    apt-get update && apt-get install -y --no-install-recommends /tmp/ttf-mscorefonts-installer_3.8.1_all.deb && \
    rm -f /tmp/ttf-mscorefonts-installer_3.8.1_all.deb && rm -rf /var/lib/apt/lists/*

# Noto Color Emoji
RUN curl -fSL "https://raw.githubusercontent.com/googlefonts/noto-emoji/${NOTO_COLOR_EMOJI_VERSION}/2D/fonts/NotoColorEmoji.ttf" -o /usr/local/share/fonts/NotoColorEmoji.ttf

# unoconverter (LibreOffice bridge) - unoconv is not packaged on Debian 13
RUN curl -fSL https://raw.githubusercontent.com/gotenberg/unoconverter/v0.1.1/unoconv -o /usr/bin/unoconverter && \
    chmod +x /usr/bin/unoconverter && \
    ln -s /usr/bin/python3 /usr/bin/python || true

# Runtime user for gotenberg
RUN groupadd --gid 1000 gotenberg && \
    useradd --uid 1000 --gid gotenberg --shell /bin/bash --home /home/gotenberg --no-create-home gotenberg && \
    mkdir -p /home/gotenberg && chown gotenberg: /home/gotenberg

COPY --from=pdfcpu-builder /pdfcpu /usr/bin/pdfcpu
COPY --from=gotenberg-builder /gotenberg /usr/bin/gotenberg
COPY --from=tika-fetch /tika-server-standard.jar /usr/bin/tika-server-standard.jar
COPY --from=gotenberg-builder /build/build/chromium-hyphen-data /opt/gotenberg/chromium-hyphen-data

COPY rootfs/ /

ENV CHROMIUM_BIN_PATH=/usr/bin/chromium \
    LIBREOFFICE_BIN_PATH=/usr/lib/libreoffice/program/soffice.bin \
    UNOCONVERTER_BIN_PATH=/usr/bin/unoconverter \
    PDFTK_BIN_PATH=/usr/bin/pdftk \
    QPDF_BIN_PATH=/usr/bin/qpdf \
    EXIFTOOL_BIN_PATH=/usr/bin/exiftool \
    PDFCPU_BIN_PATH=/usr/bin/pdfcpu \
    CHROMIUM_DISABLE_SANDBOX=true \
    CHROMIUM_HYPHEN_DATA_DIR_PATH=/opt/gotenberg/chromium-hyphen-data

EXPOSE 3000 9998

ENTRYPOINT ["/init"]