# Trusted runtime image for reference and candidate steps (ADR-0004, ADR-0006).
#
# Built by a trusted maintainer or CI from the protected branch, never from pull-request input.
# Dependencies come only from the sample app's lockfile; a step never installs anything. The
# entrypoint verifies the staged source archive before any pull-request code runs, as an
# unprivileged user.
#
# Build from the repository root (the root .dockerignore limits the context):
#   docker build -f infra/docker/runtime/Dockerfile -t dataproof-runtime:dev .

FROM ghcr.io/astral-sh/uv:0.13.10@sha256:a3ea1357342c1a4bf9a0c53a3deb1b55379aefa037338d8113d5771efa01774f AS uv

FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016 AS dependencies
COPY --from=uv /uv /usr/local/bin/uv
COPY sample-app/pyproject.toml sample-app/uv.lock /build/
ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never
RUN uv sync --frozen --no-dev --no-install-project --project /build

# Frontend dependencies, only from the frontend's lockfile, as a flat node_modules that steps
# link into the source they build (ADR-0004: the task never installs anything).
FROM node:24-slim@sha256:c86ecead9e55a5210ac1727de38a4ca840bf03dcaf34dc9749addbf383b1920c AS web-dependencies
RUN npm install --global pnpm@11.11.0
WORKDIR /opt/web
COPY sample-app/web/package.json sample-app/web/pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile --ignore-workspace --config.node-linker=hoisted

FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016
COPY --from=dependencies /opt/venv /opt/venv
COPY --from=web-dependencies /usr/local/bin/node /usr/local/bin/node
COPY --from=web-dependencies /opt/web/node_modules /opt/web/node_modules
COPY infra/docker/runtime/entrypoint.py /opt/dataproof/entrypoint.py
# /opt/web is where a step builds the verified frontend source; only the step's own user may
# write there, and only inside its own disposable container. node_modules stays root-owned.
RUN useradd --uid 10001 --user-group --no-create-home --shell /usr/sbin/nologin runner \
    && install -d -m 0755 /run/dataproof /work \
    && chown 10001:10001 /opt/web
ENV PATH=/opt/venv/bin:$PATH \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    NEXT_TELEMETRY_DISABLED=1
USER 10001:10001
WORKDIR /work
ENTRYPOINT ["/opt/venv/bin/python", "-I", "/opt/dataproof/entrypoint.py"]
