# Everyday — AI-powered e-commerce demo

A beginner-friendly local storefront with a responsive vanilla HTML/CSS/JavaScript frontend, FastAPI backend, JSON product catalogue, local shopping cart, and an optional Gemini shopping assistant. The catalogue and cart work without a Gemini key; chat is handled only by the backend.

## What is included

- Searchable, category-filterable catalogue with product details.
- Browser-persisted cart with quantity controls, stock caps, remove actions, and INR totals.
- Floating AI guide that can answer catalogue-based questions and recommend or compare matching products.
- FastAPI endpoints, Pydantic validation, a per-IP chat rate limit, request-size checks, and safe AI error messages.
- 18 sample products stored in JSON.

## Technology

- Frontend: HTML5, CSS3, vanilla JavaScript
- Backend: Python 3.10+, FastAPI, Uvicorn, Pydantic
- AI: official Google Gen AI Python SDK (`google-genai`)
- Catalogue: local JSON; cart: browser `localStorage`
- Tests: pytest, FastAPI TestClient, mocked Gemini calls

## Project structure

```text
.
├── app/
│   ├── config.py
│   ├── main.py
│   ├── routes/
│   │   ├── ai.py
│   │   └── products.py
│   ├── schemas/
│   │   ├── chat.py
│   │   └── product.py
│   └── services/
│       ├── gemini_service.py
│       └── product_service.py
├── data/
│   └── products.json
├── frontend/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── tests/
├── .env.example
├── .gitignore
└── requirements.txt
```

## Run locally

Install Python 3.10 or later. In the VS Code terminal, from this project directory:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

If PowerShell prevents environment activation, either allow it for the current terminal with `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` or call `.venv\Scripts\python.exe` and `.venv\Scripts\uvicorn.exe` directly.

Open `.env` and set `GEMINI_API_KEY` to a Google AI Studio API key to enable chat. The key stays on the backend; do not put it in frontend files or commit `.env`. Without a key, browsing and cart features still work, while chat returns a clear configuration error.

Start the backend and local frontend:

```powershell
python -m uvicorn app.main:app --reload
```

Open **http://127.0.0.1:8000** in a browser. FastAPI serves the frontend and API on the same origin. For the VS Code Live Server extension, open `frontend/index.html` with Live Server on port 5500; that origin is allowed by the default `FRONTEND_ORIGINS` configuration.

## Configuration

| Variable | Default | Description |
|---|---:|---|
| `GEMINI_API_KEY` | empty | Google AI API key; required only for chat |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Model ID, centrally configured for easy changes |
| `MAX_OUTPUT_TOKENS` | `300` | Maximum generated output tokens |
| `MAX_INPUT_CHARS` | `1000` | Maximum customer chat message length |
| `MAX_CONTEXT_PRODUCTS` | `10` | Maximum matching products sent to Gemini |
| `AI_REQUESTS_PER_MINUTE` | `10` | Chat requests per client IP per minute |
| `FRONTEND_ORIGINS` | `http://127.0.0.1:5500,http://localhost:5500` | Comma-separated CORS origin allowlist |
| `GEMINI_TIMEOUT_MS` | `20000` | Gemini HTTP timeout |
| `MAX_CHAT_REQUEST_BYTES` | `8192` | Maximum chat request body size |

Settings are loaded from `.env` at backend startup. Restart Uvicorn after changing them.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Backend health and whether AI is configured |
| `GET` | `/api/products` | All products; optional `?search=laptop&category=Laptops` |
| `GET` | `/api/products/{product_id}` | One product; `404` for an unknown ID |
| `GET` | `/api/categories` | Sorted product categories |
| `POST` | `/api/ai/chat` | Catalogue-grounded assistant; JSON body `{"message":"..."}` |

Interactive API documentation is available at **http://127.0.0.1:8000/docs**.

## Tests

```powershell
python -m pytest -q
```

Tests use a mocked Gemini response and do not call the external model. They cover health, catalogue listing and search, category filtering, product details, chat input validation, missing-key and model-failure responses, request-size rejection, and the per-IP rate limit. Cart behavior is implemented client-side and persists in `localStorage`.

## Security notes

- The Gemini SDK and API key are used only by the Python backend.
- Chat input is length-limited and validated; oversized declared request bodies are rejected.
- SlowAPI applies the configured per-IP limit to the chat endpoint.
- CORS allows only the configured local frontend origins and does not allow credentials.
- Model and catalogue errors are not returned with internal exception details.
- Do not deploy the example CORS settings or this demo storefront publicly without reviewing proxy/IP handling, abuse controls, data policy, and checkout requirements.

## Troubleshooting

- **Chat says it is not configured:** check `GEMINI_API_KEY` in `.env`, then restart the backend.
- **Chat is temporarily unavailable:** verify network access, model availability, API quota, and that the configured model is enabled for your key. Product browsing and cart still work independently.
- **Browser cannot reach the API:** use the backend-served page at port 8000, or ensure Live Server uses port 5500 and that its exact origin appears in `FRONTEND_ORIGINS`.
- **Products fail to load:** verify `data/products.json` is valid JSON and restart the API. Product images use remote Unsplash image URLs and need internet access; catalogue and cart behavior do not depend on image loading.

## Known limitations

- Demo data only; no customer accounts, server-side cart, payments, shipping, or order persistence.
- Gemini responses are constrained by prompt and relevant catalogue context, but generative systems can still make mistakes; verify important product details against the displayed catalogue.
- Product imagery is loaded from remote URLs.
- The default rate limiter uses in-memory storage, appropriate for one local process rather than a multi-worker production deployment.
