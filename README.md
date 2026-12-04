# Historic India RAG

Next.js app for semantic search and chat Q&A over historic Indian texts (Mahabharata, Ramayana, Bhagavad Gita). Embeddings live in Supabase pgvector; generation uses OpenRouter.

## How it works

![Historic India RAG workflow](docs/workflow.gif)

Offline ingest builds the vector store once. At runtime the app embeds the user question, retrieves ranked passages, and (in chat) streams a grounded answer, then may draw a sanitized animated SVG scene from that context. Follow-ups switch modes for more background, a full battle story, or an encounter inventory.

### Architecture

```mermaid
flowchart LR
  subgraph Offline["Offline ingest (local)"]
    PDF["Epic PDFs"] --> Ingest["scripts/ingest.py"]
    Ingest --> Embed1["OpenRouter embeddings"]
    Embed1 --> SB[(Supabase pgvector)]
  end

  subgraph Runtime["Runtime (Next.js / Vercel)"]
    UI["Search / Chat UI"] --> API["/api/search or /api/chat"]
    API --> Embed2["Embed query"]
    Embed2 --> SB
    SB --> Ctx["Ranked passages"]
    Ctx --> UI
    API --> LLM["OpenRouter chat stream"]
    LLM --> UI
  end
```

### Search vs chat

```mermaid
flowchart TD
  Q["User question"] --> Mode{Mode}
  Mode -->|Search| S["POST /api/search"]
  Mode -->|Chat| C["POST /api/chat"]
  S --> R["Retrieve match_chunks"]
  C --> R
  R --> Passages["Ranked passages + citations"]
  Passages --> SOut["Search results list"]
  Passages --> Prompt["Mode-aware system prompt"]
  Prompt --> Stream["Stream grounded answer"]
  Stream --> Follow{"Follow-up"}
  Follow -->|More context| BG["Background / vows / weapons"]
  Follow -->|Full battle story| Story["Step-by-step duel narrative"]
  Follow -->|More encounters| Inv["Encounter inventory"]
```

## Prerequisites

- Node.js 20+
- Python 3.11+ (ingest only)
- A [Supabase](https://supabase.com) project (free tier is fine)
- An [OpenRouter](https://openrouter.ai) API key
- The three source PDFs at the repo root (gitignored; see [Corpus](#corpus))

This repo is safe to push publicly: `.env.local`, PDFs, `node_modules/`, and build artifacts are gitignored. Never commit secrets.

## End-to-end setup

### 1. Supabase

1. Create a Supabase project.
2. Open **SQL Editor** and run the full contents of [`supabase/migrations/001_chunks.sql`](supabase/migrations/001_chunks.sql). This enables the `vector` extension, creates the `chunks` table, adds indexes, and defines the `match_chunks` RPC.
3. Run [`supabase/migrations/002_artworks.sql`](supabase/migrations/002_artworks.sql) the same way. This adds the `artworks` table and the `match_artworks` RPC used to illustrate chat answers. Optional — without it, chat falls back to a generated illustration.

No extra dashboard toggles are required beyond running those scripts.

### 2. Environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env.local
```

| Variable | Used by | Notes |
|----------|---------|-------|
| `OPENROUTER_API_KEY` | ingest + app | Required |
| `OPENROUTER_CHAT_MODEL` | app | Optional; defaults to `openai/gpt-4o-mini` |
| `OPENROUTER_EMBEDDING_MODEL` | ingest + app | Optional; defaults to `openai/text-embedding-3-small` |
| `OPENROUTER_SCENE_MODEL` | app (chat scenes) | Optional; model for post-answer SVG scenes; defaults to `OPENROUTER_CHAT_MODEL` |
| `GROQ_API_KEY` | app (chat + scenes) | Optional; when set, chat and scene prompts use Groq instead of OpenRouter. Embeddings still need `OPENROUTER_API_KEY` |
| `GROQ_CHAT_MODEL` | app | Optional; defaults to `openai/gpt-oss-120b` |
| `GROQ_SCENE_MODEL` | app (chat scenes) | Optional; defaults to `GROQ_CHAT_MODEL` |
| `SUPABASE_URL` | ingest + app | From Supabase project settings |
| `SUPABASE_SERVICE_ROLE_KEY` | ingest + app | Service role key (server-side only) |
| `POLLINATIONS_TOKEN` | app (illustrations) | Optional; without it Pollinations images are watermarked and rate-limited |
| `ILLUSTRATION_SECRET` | app (illustrations) | Optional; signs illustration proxy URLs (falls back to `OPENROUTER_API_KEY`) |

Only `OPENROUTER_API_KEY`, `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are required; every other variable is optional.

**Security:** Never commit `.env.local` or paste API keys into chat or issues. If a key is exposed, rotate it immediately in OpenRouter, Groq and Supabase.

### 3. Run the app locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Search and chat will not return results until you ingest the corpus (step 4). If port 3000 is already in use, Next.js starts on the next free port and prints the address in the terminal.

### 4. Ingest the PDF corpus

Install Python dependencies and run the offline ingest script on your machine:

```bash
pip install -r scripts/requirements.txt
python scripts/ingest.py --source all
```

The script reads PDFs from the repo root, chunks text, embeds via OpenRouter, and inserts rows into Supabase. Use `--source gita`, `--source ramayana`, or `--source mahabharata` for partial re-runs. Add `--dry-run` to extract and count chunks without API calls.

See [`scripts/README.md`](scripts/README.md) for source PDF filenames and more ingest options.

### 5. Ingest epic artwork (optional)

Chat answers are illustrated with a public-domain painting retrieved by the same vector search
used for passages. Harvest them once:

```bash
python scripts/ingest_artworks.py --source all
```

This queries Wikimedia Commons, keeps only **public-domain and CC0** files, embeds each
description, and upserts into the `artworks` table. Add `--dry-run --out artworks.json` to inspect
what would be collected without embedding or writing.

If this table is empty or the migration has not been run, chat falls back to a generated
illustration, then to an animated SVG. Nothing breaks.

### 6. Deploy to Vercel

1. Import the repo into [Vercel](https://vercel.com).
2. Set the same environment variables from step 2 in the Vercel project settings.
3. Deploy. Vercel redeploys automatically on later pushes to the production branch.

PDFs are **not** required on Vercel. Ingest runs locally once; the deployed app only queries the Supabase database at runtime.

Live demo: [https://historic-rag.vercel.app](https://historic-rag.vercel.app)

## Corpus

| `source` id | Text | Provided how |
|-------------|------|--------------|
| `gita` | `The Bhagavad Gita.pdf` | gitignored PDF at the repo root |
| `mahabharata` | `Menon_Ramesh-The-Complete-Mahabharata_-Volume-1-12.pdf` | gitignored PDF at the repo root |
| `ramayana` | Griffith, *The Rámáyan of Válmíki* (public domain) | downloaded from Project Gutenberg on first ingest |

The bundled `valmiki_ramayanam.pdf` is **not** used: it is a 339-page illustrated abridgement
(~416K characters against the Mahabharata's 11.6M), which left Ramayana retrieval running on a
fraction of the epic. The Gutenberg text is 2.35M characters across 493 cantos.

Every chunk also carries a `heading` (`Canto 21: Astika Parva`, `Book VI (Yuddhakánda), Canto CXXX:
The Consecration`, `Chapter 2`). See [`scripts/README.md`](scripts/README.md) for coverage.

## API routes

- `POST /api/search` — embed query, return ranked passages
- `POST /api/chat` — retrieve context, stream a grounded answer (default, more-context, battle-story, or encounters mode), then illustrate with a matched public-domain artwork when available (else a generated image, else a sanitized animated SVG scene)
- `GET /api/illustration` — signed proxy for generated illustrations (requires `prompt`, `seed`, and `sig`; unsigned requests are rejected, so it is not an open proxy)

Quick search request:

```bash
curl -sS http://localhost:3000/api/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"What does Krishna say about duty?","source":"gita","limit":5}'
```

`source` and `limit` are optional. `source` must be `mahabharata`, `ramayana`, or `gita`; without it, matches are pulled from each epic separately and merged by similarity so one epic cannot crowd out the others. `limit` defaults to 8 and accepts values from 1 to 20. The response is JSON with a `results` array.

Invalid input (a missing or empty `query`, an unknown `source`, or an out-of-range `limit`) returns `400` with an `error` message; missing Supabase configuration returns `503`.

Quick chat request:

```bash
curl -N http://localhost:3000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Who is stronger, Karna or Arjuna?"}]}'
```

Chat returns server-sent events for answer tokens, citations, and the optional illustration. Add `source` to limit retrieval to `mahabharata`, `ramayana`, or `gita`.

There is no `mode` field: the follow-up mode is picked from the wording of the latest user message. Invalid input (a missing or empty `messages` array, a role other than `user` or `assistant`, empty message content, no user message, or an unknown `source`) returns `400` with an `error` message; missing Supabase configuration returns `503`.

These public API routes call OpenRouter and spend credits per request.

## Acceptance checklist

After completing setup and ingest, verify:

- [ ] **Search** — A Gita-related query (e.g. "What does Krishna say about duty?") returns relevant passages with source and page badges.
- [ ] **Chat** — Chat mode streams an answer grounded in retrieved context; irrelevant queries are refused when context is empty.
- [ ] **Illustration** — After chat answers, an artwork, generated illustration, or SVG scene appears (artwork needs `002_artworks.sql` + optional artwork ingest).
- [ ] **No secrets in git** — `.env.local` is gitignored; no API keys appear in tracked files or commit history.
- [ ] **Build passes** — `npm run build` completes without errors.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run TypeScript unit tests |
| `python -m unittest scripts.test_ingest` | Run the Python ingest unit tests from the repo root |
| `python scripts/make_workflow_gif.py` | Regenerate `docs/workflow.gif` |
| `python scripts/harvest_mahabharata_topics.py` | Refresh `data/mahabharata-chapters.json` (chat scene topics) |
| `python scripts/ingest_artworks.py --source all` | Harvest public-domain epic artwork into Supabase `artworks` |
