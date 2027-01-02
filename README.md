# FAQ RAG + Local API

Answers questions from a small set of markdown FAQs, cites the source files, and exposes this as a local HTTP API.

| File | Role |
|---|---|
| `rag_core.py` | RAG core: chunk, embed, retrieve, generate, cite |
| `api_server.py` | FastAPI wrapper: `GET /health`, `POST /ask`, validation, status codes |
| `faqs/` | Sample corpus |
| `tests/` | Offline tests; they never call OpenAI |
| `plan.md` | Requirements and how the build was phased |
| `postman_collection.json` | Live API tests for Postman: import it, start the server, run the collection |
| `docs/index.html` | [Interactive walkthrough](https://anandcpm.github.io/rag-api/) of the architecture and data flow. Open the HTML file locally to preview it. |

## Quick start

Requires Python 3.10 or newer. Python 3.13 is recommended. Check your installed version with `python3 --version`. If you're using an older version, install a supported Python release before creating the virtual environment.

You'll also need an OpenAI API key with access to the configured models. Run steps 1–4 in the same Terminal window.

### 1. Clone the repository

```bash
git clone https://github.com/anandcpm/rag-api.git
cd rag-api
```

### 2. Create the virtual environment and install dependencies

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python --version  # Expect Python 3.13.x
python -m pip install -r requirements.txt
```

### 3. Enter your API key

In macOS Terminal (zsh), run this block and paste your key at the prompt. Press Enter. The key stays hidden.

```bash
read -s "OPENAI_API_KEY?Enter OpenAI API key: "
export OPENAI_API_KEY
echo
```

### 4. Start the server

```bash
python -m uvicorn api_server:app --host 127.0.0.1 --port 8000
```

### 5. Test the API

Leave the server running.

**Recommended · Postman** — In the Postman desktop app, select **Import** and choose [postman_collection.json](postman_collection.json). Open **RAG API test scenarios** and select **Run** to run all 12 requests. The collection uses `http://127.0.0.1:8000` by default.

Here are a few examples. See [Results](#results) for all expected outcomes.

| Test | Example | Expected |
|---|---|---|
| Multi-document retrieval | How do I reset my password and turn on SSO? | The answer cites both `faq_auth.md` and `faq_sso.md`. |
| Equity vesting | How much of my equity is vested after 3 years? | 55% vested, citing `faq_employee.md`. |
| Missing information | What is the dress code? | The answer says the FAQs don't provide the information and cites no file. |
| Retrieval with `top_k=1` | When are equity grants reviewed? | March, citing `faq_employee.md`, with at least two distinct files in `sources`. |
| Input validation | Blank question or `top_k=11` | HTTP 400 |
| Wrong method | `GET /ask` | HTTP 405 |

**Quick check with curl** — Open a second Terminal window and run both checks.

```bash
curl -s http://127.0.0.1:8000/health
# {"status":"ok"}

curl -s -X POST http://127.0.0.1:8000/ask -H 'Content-Type: application/json' \
  -d '{"question":"How do I reset my password?","top_k":4}'
# {"answer":"Use the reset link on the login page. [faq_auth.md]","sources":["faq_auth.md","faq_sso.md"]}
```

To reuse the key in a file, put `OPENAI_API_KEY=sk-...` in `.env` (ignored by Git) and load it with `set -a; source .env; set +a`.

Without the server: `python rag_core.py`. Tests: `pip install -r requirements-dev.txt && pytest`.

## API

`POST /ask` takes `{"question": string, "top_k"?: integer}`. `question` is 1 to 1000 characters; `top_k` is 1 to 10, default 4.

| Status | When | Body |
|---|---|---|
| 200 | Success | `{"answer": "...", "sources": ["..."]}`, never any other keys |
| 400 | Blank or missing `question`, `top_k` out of range or not an integer, unknown field, invalid JSON | `{"detail": "top_k: Input should be ..."}` |
| 500 | Anything that fails on our side, including OpenAI errors | `{"detail": "Internal error"}`; details go to the server log only |

## Configuration

All from environment variables. The app refuses to start without `OPENAI_API_KEY`.

| Variable | Default | |
|---|---|---|
| `EMBED_MODEL` | `text-embedding-3-small` | |
| `LLM_MODEL` | `gpt-6-luna` | |
| `FAQ_DIR` | `./faqs` | |
| `CHUNK_SIZE` | `200` | Maximum characters of answer text per chunk |
| `TOP_K_DEFAULT` | `4` | |
| `OPENAI_TIMEOUT` | `20` | Seconds per attempt |
| `OPENAI_MAX_RETRIES` | `2` | Retries on timeouts, rate limits and server errors |

## How it works

1. **Chunk.** Each file is split into question/answer entries, and each answer into sentence-aligned chunks of up to 200 characters. Every chunk starts with its document title and question.
2. **Embed.** At startup, all chunks are embedded in one request and kept in memory as a matrix of unit-length rows.
3. **Retrieve.** The question is embedded the same way. A matrix product gives the cosine similarities, and the top 4 chunks are kept.
4. **Generate.** The model answers only from those chunks, cites filenames inline, or says it doesn't know.
5. **Cite.** `sources` lists the files the answer cites, topped up to two with the next best retrieved file.

## Design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Split by question, then sentence | Plain 200-character slices cut words in half and mix unrelated answers | Assumes FAQ-shaped markdown |
| Repeat the question on every chunk | The second half of a long answer still names its topic | Full chunks run slightly over 200 characters (longest: 222) |
| In-memory matrix, no vector database | Exact and instant for 6 chunks, with nothing to deploy | Re-embeds the corpus on every start |
| Add a chunk from a second file when the top 4 share one | Meets the two-source rule without losing a better match | That file may be only loosely related |
| Cited files first in `sources` | Shows what supports the answer; invented filenames are ignored | An "I don't know" answer still lists two files |
| Index built at startup, not import | A bad key or empty corpus stops the server at once; tests stay offline | Startup needs OpenAI to be reachable |
| Bad input returns 400, not FastAPI's 422 | The brief asks for 400 | The generated `/docs` page still mentions 422 |
| Newer default models than the starter | [OpenAI lists](https://developers.openai.com/api/docs/deprecations) `gpt-3.5-turbo` as shut down on 2026-10-23 | |

**Extras.** Model calls have a timeout and retries. The log has one line per question with the time taken and the similarity scores, but not the question text, which may be personal.

## Results

These are the expected results from [postman_collection.json](postman_collection.json). Each `POST /ask` question should return HTTP 200 with only `answer` and `sources`, and at least two distinct filenames in `sources`. Postman checks the quoted phrases in `answer` case-insensitively and checks filenames exactly.

| Question | `top_k` | Expected answer | Citation checks |
|---|---|---|---|
| How do I reset my password? | 4 (default) | Use the reset link on the “login page”. | `faq_auth.md` in the answer and first in `sources` |
| How much of my equity is vested after 3 years? | 4 (default) | “55%” is vested. | `faq_employee.md` in the answer and first in `sources` |
| How do I reset my password and turn on SSO? | 4 (default) | Use the reset link on the “login page” and contact your “admin” to enable SSO. | `faq_auth.md` and `faq_sso.md` in the answer |
| What is the dress code? | 4 (default) | I don’t know based on the FAQs. Required phrase “know based on the FAQs”. | No `.md` in the answer |
| When are equity grants reviewed? | 1 | Grants are reviewed annually in “March”. | `faq_employee.md` in the answer and first in `sources` |

The first four requests omit `top_k`. The last explicitly sets `top_k` to 1. When the selected passages cover only one file, retrieval adds the best passage from another file.

### API contract checks

- `GET /health` returns HTTP 200 with `{"status":"ok"}`.
- `GET /ask` returns HTTP 405.
- Each invalid `POST /ask` below returns HTTP 400 with a JSON object containing only the indicated `detail`.

| Request body | Expected `detail` |
|---|---|
| `{"question": "   "}` | `question: String should have at least 1 character` |
| `{"question": "What is the PTO policy?", "top_k": 11}` | `top_k: Input should be less than or equal to 10` |
| `{"question": "What is the PTO policy?", "top_k": "4"}` | `top_k: Input should be a valid integer` |
| `{"question": "What is the PTO policy?", "topk": 4}` | `topk: Extra inputs are not permitted` |
| `{"question": "What is the PTO policy?"` | `body is not valid JSON` |

## Scaling this up

Roughly in the order the need would appear:

1. **Evaluation set:** a file of questions with expected sources, run on every change.
2. **Similarity floor:** skip the model call when nothing scores well. Use a labeled evaluation set to choose a cutoff.
3. **Persistent index:** a vector store such as pgvector, re-embedding only the files that changed.
4. **Hybrid search and reranking:** once there are enough documents for near-misses to matter.
5. **Service concerns:** authentication, rate limits, and metrics before exposing it beyond one machine.

## Troubleshooting

If the API server raises `TypeError: unsupported operand type(s) for |: 'type' and 'NoneType'` at `np.ndarray | None`, you're running Python 3.9 or older. This union syntax requires Python 3.10 or newer.

Install the recommended Python 3.13 with [Homebrew](https://brew.sh/). If you already have Python 3.13, skip this command.

```bash
brew install python@3.13
```

If the old virtual environment is active, run `deactivate`. From the `rag-api` directory, move it aside with `mv .venv .venv-old`. Resume Quick start at step 2 to create a new environment and restart the server.
