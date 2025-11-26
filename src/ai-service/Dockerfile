# Multi-stage build: build wheels in a builder image, produce a minimal runtime image
FROM python:3.12.7-slim AS builder

# Do not write .pyc files and ensure output is logged immediately
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

ARG APP_VERSION=0.1.0

# Copy only requirements first to leverage Docker layer caching
COPY requirements.txt .

# Install build dependencies, build wheels, then remove build deps to reduce final image content
RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential gcc libssl-dev \
    && python -m pip install --upgrade pip wheel setuptools \
    && pip wheel --no-cache-dir --no-deps -r requirements.txt -w /wheels \
    && apt-get purge -y --auto-remove build-essential gcc libssl-dev \
    && rm -rf /var/lib/apt/lists/*

# Runtime image
FROM python:3.12.7-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# Create an unprivileged user and app dir
RUN groupadd --system appgroup \
    && useradd --system --gid appgroup --home-dir /app --shell /usr/sbin/nologin appuser \
    && mkdir /app \
    && chown appuser:appgroup /app

WORKDIR /app

# Install minimal runtime packages (ca-certificates required by many libs; curl used by HEALTHCHECK)
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

# Install wheels produced in builder stage
COPY --from=builder /wheels /wheels
RUN python -m pip install --no-deps --no-cache-dir /wheels/*.whl \
    && rm -rf /wheels

# Copy application code as non-root user
COPY --chown=appuser:appgroup . .

ARG APP_VERSION=0.1.0
ENV APP_VERSION=${APP_VERSION}

EXPOSE 5001

# Run as unprivileged user
USER appuser

# Lightweight healthcheck (adjust endpoint as needed)
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://127.0.0.1:5001/health || exit 1

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5001"]