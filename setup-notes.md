# Setup Notes

- Created a fresh project virtual environment at `.venv` because older course virtualenvs pointed to a missing Python 3.11 executable.
- Installed dependencies with a longer pip timeout after the first attempt timed out while downloading the large `torch` wheel.
- Docker Desktop was not running initially, so Weaviate returned no response. Starting Docker Desktop and then running `docker start weaviate` brought `http://localhost:8080/v1/.well-known/ready` back to HTTP 200.
- On local Windows/Python 3.12, running tests needs UTF-8 mode for the bundled JSONL files: set `PYTHONUTF8=1` before `pytest tests/ -v`.
