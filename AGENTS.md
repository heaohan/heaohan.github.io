## Local verification

- Use uv for all local Python: `uv run python ...`. Never use global/system Python for verification scripts.
- This applies to local checks only. CI workflow steps (.github/workflows/) may use the runner's python3.
