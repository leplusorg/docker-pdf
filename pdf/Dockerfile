FROM alpine:3.23.0@sha256:51183f2cfa6320055da30872f211093f9ff1d3cf06f39a0bdb212314c5dc7375

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    coreutils=9.8-r1 \
    curl=8.23.0-r0 \
    ghostscript=10.08.0-r0 \
    git=2.52.1-r0 \
    jq=1.8.2-r0 \
    libreoffice=25.8.1.1-r5 \
    openjdk21-jre-headless=21.0.13.1_p2-r0 \
    pandoc-cli=3.8.2.1-r0 \
    pdfgrep=2.2.0-r1 \
    pipx=1.8.0-r0 \
    poppler-utils=25.12.0-r0 \
    py3-pip=25.1.1-r2 \
    python3=3.12.16-r0 \
    qpdf=12.2.0-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

COPY pipx /tmp/pipx

# Each pipx/*/requirements.txt is a pip-compile lock, with hashes, of the
# requirements.in next to it. Install the pip of pipx's shared venv, then each
# app in its own venv. --require-hashes fails the build if a package is missing
# from the lock. The shared venv is created by hand, as pipx would, because
# pipx upgrades its pip with an unpinned "pip >= 23.1", which the old pip
# bundled with Python 3.12 rejects under --require-hashes even with a
# constraint. Once the venv has the locked pip, pipx leaves it alone.
RUN pipx ensurepath --global \
    && shared="$(pipx environment --global --value PIPX_SHARED_LIBS)" \
    && python3 -m venv --clear "${shared}" \
    && "${shared}/bin/python" -m pip install --no-cache-dir --require-hashes --requirement=/tmp/pipx/_shared/requirements.txt \
    && for app in /tmp/pipx/[!_]*/; do \
        pipx install --global --pip-args="--no-cache-dir --require-hashes --constraint=${app}requirements.txt" "$(sed -e 's/#.*//' -e '/^[[:space:]]*$/d' "${app}requirements.in")" || exit 1; \
    done \
    && rm -rf /tmp/pipx

# pdftk-java is neither packaged by Alpine nor published to a repository that
# Dependabot can track, so its version and checksum are pinned here and the
# PDFTK Check Versions workflow reports new releases.
ARG PDFTK_VERSION=v3.3.3
ARG PDFTK_SHA256=a694d49bd03e1edd4c23b3ba808bc221eb8a8ccfe7bfd2a0a884b2b2fb425188

RUN mkdir -p /opt/pdftk/lib \
    && curl -s -S -f -o /opt/pdftk/lib/pdftk-all.jar \
    "https://gitlab.com/api/v4/projects/5024297/packages/generic/pdftk-java/${PDFTK_VERSION}/pdftk-all.jar" \
    && echo "${PDFTK_SHA256}  /opt/pdftk/lib/pdftk-all.jar" | sha256sum -c - \
    && chmod -R o+rX /opt/pdftk

COPY pdftk /usr/bin/pdftk

RUN chmod 755 /usr/bin/pdftk

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
