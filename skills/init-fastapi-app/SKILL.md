---
name: init-fastapi-app
description: Scaffold a new local FastAPI application with uv, a health endpoint, a pytest smoke test, and local Git setup. Use for a new app in a repository root or subdirectory.
---

# Initialize a FastAPI app

1. Resolve the destination and project name from the request and workspace. Inspect project instructions and the destination, including hidden files. Check for conflicts with `pyproject.toml`, `uv.lock`, `main.py`, `tests/test_health.py`, and the managed `.venv` directory before writing. Include directory/file mismatches in the check. Stop and report any conflict. An existing README or `.gitignore` can be kept. Check that `uv` and Git are available.
2. Create the destination directory if needed. From there, run `uv init --bare --no-workspace --name <project-name>`, adding `--python <version>` if requested. Add FastAPI and Uvicorn with `uv add fastapi uvicorn` and test dependencies with `uv add --dev pytest httpx`. Keep the generated `uv.lock`.
3. Create `main.py` with `app = FastAPI()` and a `GET /health` route returning `{"status": "ok"}`. Create `tests/test_health.py` using `fastapi.testclient.TestClient` to assert HTTP 200 and the JSON response. Use `uv run python -m pytest` from the app root so the test can import `app` from `main`.
4. Create or extend the destination `.gitignore` with `.venv/`, `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `dist/`, `.env`, and `.env.*`. Preserve existing entries and exceptions, and allow a shareable `.env.example` with `!.env.example` when adding `.env.*`. Keep `uv.lock` trackable. If there is no README, add a short one with `uv sync`, `uv run uvicorn main:app --reload`, the health URL, and the test command.
5. Check `git rev-parse --is-inside-work-tree` from the app directory. Reuse the repository if it returns `true`. Run `git init` there only if Git reports the destination is outside a repository. Leave commits, remotes, remote repository creation, and pushes to the user.
6. Run `uv run python -m pytest`. Report the app path, the test result, the launch command, and whether Git was initialized or reused. If a prerequisite or dependency install blocks verification, report the failure and the files already created.
