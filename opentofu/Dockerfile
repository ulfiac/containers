FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

ARG OPENTOFU_VERSION

LABEL org.opencontainers.image.title="opentofu" \
      org.opencontainers.image.description="opentofu" \
      org.opencontainers.image.source="https://github.com/ulfiac/containers"

RUN apk add --no-cache \
    ca-certificates \
    curl \
    unzip

# Install OpenTofu
RUN set -eux; \
    ARCH="arm64"; \
    ZIP="tofu_${OPENTOFU_VERSION}_linux_${ARCH}.zip"; \
    cd /tmp; \
    curl -fsSL \
        "https://github.com/opentofu/opentofu/releases/download/v${OPENTOFU_VERSION}/${ZIP}" \
        -o "${ZIP}"; \
    curl -fsSL \
        "https://github.com/opentofu/opentofu/releases/download/v${OPENTOFU_VERSION}/tofu_${OPENTOFU_VERSION}_SHA256SUMS" \
        -o tofu_SHA256SUMS; \
    grep -F " ${ZIP}" tofu_SHA256SUMS > tofu_SHA256SUMS.filtered; \
    sha256sum -c tofu_SHA256SUMS.filtered; \
    unzip "${ZIP}" -d /usr/local/bin; \
    rm "${ZIP}" tofu_SHA256SUMS tofu_SHA256SUMS.filtered; \
    tofu --version

RUN addgroup -g 1001 opentofu && \
    adduser -D -u 1001 -G opentofu opentofu

USER 1001:1001

ENTRYPOINT ["tofu"]
