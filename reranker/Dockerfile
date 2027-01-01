# Cross-encoder reranker (ADR 0030). CPU only; the model (about 2.3 GB) is downloaded on first start into /models,
# a volume, so it survives image rebuilds. Base images pinned by digest.
#   docker compose -f deploy/docker-compose.yml --profile reranker up -d --build

FROM ghcr.io/astral-sh/uv:0.13.6@sha256:af22a52f5eafef3d78e551599d405c02df61919d18028f0cea8eda93bc9986d0 AS uv

FROM python:3.15.3-slim-trixie@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a AS build
COPY --from=uv /uv /usr/local/bin/uv
WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
COPY pyproject.toml uv.lock ./
# Exactly the lock file's versions, without the test dependencies.
RUN uv sync --frozen --no-dev --no-install-project

FROM python:3.15.3-slim-trixie@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a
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
