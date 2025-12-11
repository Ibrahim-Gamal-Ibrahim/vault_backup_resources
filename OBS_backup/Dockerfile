# -------------------------------------------------------
# Base image: Debian-based Vault image (NOT Alpine)
# -------------------------------------------------------
FROM hashicorp/vault:1.18

USER root

# -------------------------------------------------------
# Install required tools
# -------------------------------------------------------
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        bash curl wget ca-certificates tar && \
    rm -rf /var/lib/apt/lists/*

# -------------------------------------------------------
# Install Huawei OBS obsutil (AMD64, glibc)
# -------------------------------------------------------
ENV OBSUTIL_VERSION=5.5.14

RUN mkdir -p /opt/obsutil && \
    wget https://obs-community-intl.obs.ap-southeast-1.myhuaweicloud.com/obsutil/current/obsutil_linux_amd64.tar.gz \
        -O /opt/obsutil/obsutil_linux_amd64.tar.gz && \
    tar -xzvf /opt/obsutil/obsutil_linux_amd64.tar.gz -C /opt/obsutil && \
    OBS_DIR=$(find /opt/obsutil -maxdepth 1 -type d -name "obsutil_linux_*") && \
    chmod 755 "$OBS_DIR/obsutil" && \
    mv "$OBS_DIR/obsutil" /usr/local/bin/obsutil && \
    rm -rf /opt/obsutil

# -------------------------------------------------------
# Create directory for backups
# -------------------------------------------------------
RUN mkdir -p /backup && chmod -R 777 /backup

WORKDIR /backup

ENTRYPOINT ["/bin/bash", "-c"]
