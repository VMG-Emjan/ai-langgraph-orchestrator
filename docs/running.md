[← Back to README](../README.md)

# Running and testing

## Run it

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DEEPSEEK_API_KEY=sk-...        # Windows PS: $env:DEEPSEEK_API_KEY="sk-..."
python examples/run_example.py

# or serve the full API locally (same app as the live Space):
uvicorn app.main:app --port 7860
```

### Tests (no API key required)

```bash
pytest -q
```

The DeepSeek LLM is monkeypatched in tests, so the suite is deterministic and
green in CI without any secret.

## CI

`.github/workflows/ci.yml` runs `ruff` + `pytest` on every push/PR. No
`DEEPSEEK_API_KEY` is needed — the LLM nodes are mocked in tests.

[← Back to README](../README.md)
