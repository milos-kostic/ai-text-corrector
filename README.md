# Text Corrector API

A small REST API in Python/Flask that fixes common English spelling and grammar mistakes.
Today the correction logic is **rule-based** (custom regular expressions and word lists), with no external AI service.
The project is **AI-ready**: every corrector implements the same `BaseCorrector` interface, so an AI/LLM-based corrector can be plugged in next to the rule-based ones without changing the API.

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

## AI-ready design

All correctors extend `BaseCorrector` (`app/correctors/base_corrector.py`), which defines two methods: `setup_dictionaries()` and `core_correction_logic(text)`.
Shared pre- and post-processing (protecting URLs, e-mails, hashtags and @mentions from changes, whitespace and quote normalization, punctuation spacing, sentence capitalization, and skipping input with suspicious patterns) lives in the base layer.
A new corrector, for example one that calls an LLM, only has to implement `core_correction_logic()`; it gets the same input protection, endpoints and tests.
The rule-based correctors stay useful as a fast, free and predictable baseline or fallback.

## Status

Learning project, not a production service: there is no authentication or rate limiting in this version.
