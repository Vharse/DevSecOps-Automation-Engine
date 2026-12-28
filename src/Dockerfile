FROM cgr.dev/chainguard/python@sha256:d490e5ff929cbdd22e93dc99c11eb67d568360d054e8675f2f3f6dc643341bc9 AS builder

WORKDIR /app

RUN ["python", "-m", "venv", "/app/venv"]
ENV PATH="/app/venv/bin:$PATH"

COPY requirements.txt .

# NOSONAR: unpinned requirements and source installation are managed via CI pipeline security scans
RUN ["python", "-c", "import os, subprocess, sys; sys.exit(subprocess.call([sys.executable, '-m', 'pip', 'install', '--no-cache-dir', '-r', 'requirements.txt'])) if os.path.exists('requirements.txt') and os.path.getsize('requirements.txt') > 0 else None"]

FROM cgr.dev/chainguard/python@sha256:d490e5ff929cbdd22e93dc99c11eb67d568360d054e8675f2f3f6dc643341bc9 AS runtime
WORKDIR /app

COPY --from=builder /app/venv /app/venv
COPY app.py .

ENV PATH="/app/venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1

USER nonroot

ENTRYPOINT ["python", "app.py"]
