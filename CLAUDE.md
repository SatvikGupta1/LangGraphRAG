# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

LangGraphRAG is a terminal-based Retrieval-Augmented Generation (RAG) chatbot built with **LangGraph**, **LangChain**, **OpenAI** and **Chroma**. It answers questions about the Stanford CS324 "Large Language Models" lecture notes (plus any other documents placed in the data directory). A graph of LLM-powered nodes routes, retrieves, grades, generates and self-checks every answer.

Source docs flow: web pages / PDFs -> PDF -> Markdown (`modules/processDocs.py`) -> chunked + embedded into Chroma (`modules/loader.py`) -> queried by the graph (`modules/graph.py`, `modules/nodes.py`) -> interactive loop (`main.py`).

## Repository layout

```
main.py                   Entry point: builds retriever, models, graph; runs the input() chat loop
requirements.txt          Python dependencies (unpinned)
.env.example              Template for the required .env file
README.md                 Setup instructions for users
architecture/             Diagrams: RAG.png (query flow), vectordb_creation.png (ingestion flow)
data/pdf/                 Source / intermediate PDFs (lectures, sample large PDFs, a password-locked PDF for testing skips)
data/md/                  Markdown converted from the PDFs; this is what gets indexed (DATA_DIR)
data/model-table.md       Reference table of models
modules/
  graph.py                GraphState (TypedDict) and Graph.create(nodes): wires nodes and edges
  nodes.py                Nodes class: node functions (retrieve, generate, grade_documents, transform_query) and edge functions (route_question, decide_to_generate, grade_generation_v_documents_and_question)
  models.py               Prompt + LLM chains: Router, DocGrader, Generator, HallucinationGrader, AnswerGrader, QuestionRewriter (each exposes static get_model())
  loader.py               Loader: builds/loads the Chroma vector store and returns a retriever
  processDocs.py          Standalone script: URL -> PDF (pdfkit/wkhtmltopdf) and PDF -> Markdown (pymupdf4llm)
```

## Setup and running

```sh
python3.12 -m venv venv && source venv/bin/activate
pip install -r requirements.txt        # also needs wkhtmltopdf on the system for URL -> PDF
cp .env.example .env                   # then set OPENAI_API_KEY
python modules/processDocs.py          # optional: (re)build data/md from data/pdf or URLS
python main.py                         # start the chat loop; type "exit" to quit
```

Notes:
- `processDocs.py` and `main.py` read paths like `./data/md` relative to the **current working directory**, so run both from the repo root.
- On start, `Loader.get_retriever()` prompts on stdin if the persist directory exists: `n` reuses the existing DB, any other answer **re-indexes everything** (and appends to the existing collection, which can create duplicates; delete `db_md/` for a clean rebuild).
- `main.py` makes real OpenAI calls on every question (many calls per question: routing, per-document grading, generation, two graders). Do not run it casually; it costs money and needs a valid key.
- There is no test suite, linter config, or CI in the repo.

## Environment variables (.env, git-ignored)

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | Required for chat + embeddings |
| `DATA_DIR` | Markdown directory that is indexed (default `./data/md`) |
| `INTERMEDIATE_PDF_DIR` | PDF directory used by `processDocs.py` (default `./data/pdf`) |
| `PERSISTANT_STORAGE_DIR` | Chroma persist dir (default `./db_md`) (note the spelling; it is the real variable name, do not "fix" it) |
| `DEBUG` | `True` prints node/decision tracing in `nodes.py` |
| `REGENERATION_THRESHOLD` | Max regenerate attempts before accepting an answer (required, `int()` is called on it at import) |
| `RERETREVIAL_THRESHOLD` | Max query-rewrite/re-retrieval attempts (required, same) |
| `URLS` | Comma-separated pages to download when `GET_WEB_PAGES_TO_PDF=True` |
| `GET_WEB_PAGES_TO_PDF` | `True`/`False` string: download `URLS` to PDFs (this **deletes all files in the PDF dir first**) |
| `CONVERT_PDF_TO_MD` | `True`/`False` string: convert PDFs to MD (this **deletes all files in `DATA_DIR` first**) |
| `LLAMA_CLOUD_API_KEY` | Unused currently |

Never commit `.env` or real keys. Only edit `.env.example`, and keep its keys fake.

## Architecture: the LangGraph flow

State (`GraphState` in `graph.py`): `question`, `generation`, `documents`, `message_history`. Every node must return all keys it wants preserved (notably `message_history`), as the code passes them explicitly.

```
entry -> route_question
  casual_convo -> generate_conv_reply (same fn as generate) -> END
  vectorstore  -> transform_query -> retrieve -> grade_documents
                    -> decide_to_generate
                         no relevant docs and re-retrieval budget left -> transform_query (loop)
                         otherwise -> generate
                    generate -> grade_generation_v_documents_and_question
                         not grounded      -> generate (retry)
                         grounded but off-topic -> transform_query
                         grounded and useful    -> END
```

Key behaviours to preserve or be aware of:
- **Retry budgets** are tracked in the *class attributes* `REGENERATION_COUNT` / `RERETREVIAL_COUNT` on `Nodes` (set via `self.` so they become instance attributes) and reset in `route_question` per user turn. They are not in graph state.
- **Conversation memory** is a plain list of strings in `message_history` (`"msg number [n] user : ..."` / `agent : ...`). `route_question` appends the user message; `main.py` appends the agent reply after the run. The history is concatenated into the generation context together with retrieved docs.
- The `retrieve -> grade_documents` step grades each retrieved doc with a separate LLM call (expensive; the retriever uses Chroma defaults, k=4).
- Router outputs `datasource` of `casual_convo` or `vectorstore` (structured output). Note that `route_question` implicitly returns `None` for any other value, which would break the graph.

## Models

All chains live in `modules/models.py` and share a pattern: a Pydantic output schema (for graders/router, via `with_structured_output`), a prompt, an LLM, and a `get_model()` static method returning the composed chain. LLM is `gpt-3.5-turbo(-0125)` with `temperature=0` throughout. Prompts are tuned to the CS324 / LLM course topic (Router, Generator, QuestionRewriter mention it explicitly), so changing the corpus means updating those prompts too.

## Conventions and gotchas

- Style in the repo is informal: 4-space indent, some commented-out dead code, minimal type hints, docstrings in the Google-style `Args:/Returns:` form on node functions. Match the surrounding style; do not do drive-by reformatting.
- `cite_mapper` in `main.py` uses Windows-style paths (`data\\L1-...`); the repo was authored on Windows (README mentions `choco`). Paths in doc `metadata["source"]` therefore differ by OS.
- `requirements.txt` lists stdlib modules (`os`, `hashlib`) and some questionable packages (`langchain_schema`, `langchain_hub`), and omits `pymupdf4llm`, `chromadb`, `unstructured`/`markdown` used by the code. `python-magic-bin` is Windows/macOS only. Expect install friction on Linux; fix requirements rather than the code if asked.
- `db_md/` (Chroma store) and `.env` are git-ignored. `data/pdf` includes large sample PDFs (e.g. Intel SDM) used to test limits; avoid re-indexing them unless asked, as embedding cost is significant.
- `locked-needs-password.pdf` is intentionally unreadable to test that conversion skips such files.
- Importing `modules.nodes` fails without `REGENERATION_THRESHOLD` and `RERETREVIAL_THRESHOLD` in the environment.

## Working guidelines for Claude

- Prefer small, targeted edits; this is a small hobby-scale codebase with no tests, so reason carefully about graph state flow when changing nodes/edges and verify by reading the code or with cheap mocks rather than live OpenAI calls.
- Do not make network or paid API calls (OpenAI, URL downloads) without the user asking.
- Do not delete `data/` contents or `db_md/` without being asked; `processDocs.py` already deletes directories' contents when its flags are `True`, so be careful running it.
- When adding a feature, update `README.md` setup steps and `.env.example` if new configuration is introduced.
- Develop on branch `claude/dazzling-einstein-xpl2oj`; do not open a pull request unless asked.
