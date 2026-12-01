# Cross-encoder reranker (ADR 0030). CPU only; the model (about 2.3 GB) is downloaded on first start into /models,
# a volume, so it survives image rebuilds. Base images pinned by digest.
#   docker compose -f deploy/docker-compose.yml --profile reranker up -d --build

FROM ghcr.io/astral-sh/uv:0.13.6@sha256:af22a52f5eafef3d78e551599d405c02df61919d18028f0cea8eda93bc9986d0 AS uv

FROM python:3.15.2-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e AS build
COPY --from=uv /uv /usr/local/bin/uv
WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
COPY pyproject.toml uv.lock ./
# Exactly the lock file's versions, without the test dependencies.
RUN uv sync --frozen --no-dev --no-install-project

FROM python:3.15.2-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e
RUN useradd --system --uid 10001 --create-home reranker \
    && mkdir /models && chown reranker /models
WORKDIR /app
COPY --from=build /app/.venv /app/.venv
COPY app.py ./
ENV PATH=/app/.venv/bin:$PATH HF_HOME=/models PYTHONUNBUFFERED=1
USER reranker
EXPOSE 8000
# Answers only once the model is loaded; the first start downloads it, hence the long start period.
HEALTHCHECK --interval=10s --timeout=5s --start-period=10m --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=4)"]
CMD ["uvicorn", "app:main", "--factory", "--host", "0.0.0.0", "--port", "8000", "--no-access-log"]
