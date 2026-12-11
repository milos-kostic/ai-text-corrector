# Text Corrector API

A small REST API in Python/Flask that fixes common English spelling and grammar mistakes.
The correction logic is **rule-based** (custom regular expressions and word lists), with no external AI service.

## Endpoints

| Method | Path | Body | Description |
|---|---|---|---|
| GET | `/` | – | Service info and list of endpoints |
| GET | `/health` | – | Health check (503 if a corrector failed to load) |
| POST | `/correct` | `{"text": "..."}` | Full correction (spelling + grammar) |
| POST | `/correct/spelling` | `{"text": "..."}` | Spelling only |
| POST | `/correct/grammar` | `{"text": "..."}` | Grammar only |
| POST | `/correct/batch` | `{"texts": ["...", "..."]}` | Up to 100 texts at once |

Limits: `text` must be a string of at most 50,000 characters; a batch holds at most 100 texts.

Example:

```bash
curl -X POST http://127.0.0.1:5000/correct \
     -H "Content-Type: application/json" \
     -d '{"text": "i has went to the store yesterday"}'
```

Response:

```json
{"original": "...", "corrected": "...", "changed": true}
```

## Run locally

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python run.py                   # Waitress server on http://127.0.0.1:5000
```

## Tests

The tests are integration scripts that call the running API (start `python run.py` first):

```bash
cd backend
python run_all_tests.py
```

They cover spelling, grammar, contextual spelling, capitalization of "I", apostrophes, edge cases and a performance benchmark.
Generated reports go to `code_and_tests_collected/` and `outputs/` (not versioned).

## Project structure

```
backend/
├── app/
│   ├── main.py                 # Flask app and endpoints
│   ├── simple_error_handler.py # logging, error handling, request validation
│   ├── correctors/             # spelling, grammar and contextual correctors
│   └── tests/                  # integration tests and benchmarks
├── run.py                      # production entry point (Waitress)
├── run_all_tests.py            # runs all tests and collects reports
└── requirements.txt
```

## Status

Learning project, not a production service: there is no authentication or rate limiting in this version.
