from python:3.13.11-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/


Workdir /code
ENV PATH="/code/.venv/bin:$PATH"
Copy pyproject.toml .python-version uv.lock ./
run uv sync --locked
copy pipeline.py .

Entrypoint [ "python", "pipeline.py"]