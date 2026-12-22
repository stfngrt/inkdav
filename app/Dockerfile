FROM python:3.12-slim AS base

# WeasyPrint needs Pango/Cairo for layout and font rendering
RUN apt-get update && apt-get install -y --no-install-recommends \
    libfreetype6 \
    libharfbuzz-subset0 \
    fonts-dejavu-core \
    fontconfig \
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libpangoft2-1.0-0 \
    libcairo2 \
    libglib2.0-0t64 \
    && fc-cache -fv \
    && rm -rf /var/lib/apt/lists/*

RUN python -m pip uninstall -y pip
WORKDIR /app

FROM ghcr.io/astral-sh/uv:latest AS uv

FROM base AS dependencies
ENV PATH="/app/.venv/bin:$PATH"
COPY pyproject.toml uv.lock ./


FROM dependencies AS runtime

RUN --mount=from=uv,source=/uv,target=/bin/uv uv sync --locked --no-dev --no-cache

COPY *.py ./
COPY templates/ ./templates/
COPY static/ ./static/

EXPOSE 8080
EXPOSE 5000

CMD ["python", "server.py"]


FROM dependencies AS test

RUN --mount=from=uv,source=/uv,target=/bin/uv uv sync --locked --no-cache

COPY . .

CMD ["python", "-m", "pytest"]
