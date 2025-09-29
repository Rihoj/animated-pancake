# Testing

Unit tests live under `infrastructure/functions/tests/`.

To run tests locally:

```bash
# From the repository root (ensure your project's venv is active if you use one)
source .venv/bin/activate
cd infrastructure/functions
pip install -r requirements.txt   # optional for runtime deps
pip install pytest                 # install pytest in your dev env
pytest -q
```

The repository includes tests for the PKCE helper functions that verify:

- Generated `code_verifier` length and characters
- `code_challenge` equals SHA256+base64url of the verifier
