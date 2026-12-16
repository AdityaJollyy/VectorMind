# VectorMind

> Upload a document, a web page or some text, and chat with it. Answers come only from what is in that source, streamed back word by word.

VectorMind is a NotebookLM-style app built on Retrieval-Augmented Generation (RAG). It turns each source into searchable chunks in a vector database, then answers your questions using only the most relevant pieces.

**Stack:** React 19 · TypeScript · Vite · Node 24 · Express 5 · MongoDB · Qdrant · Gemini

**Live demo:** not deployed yet.

---

## What it does

1. You sign up and add a source: a **PDF, Word (DOCX), CSV or TXT** file, some **pasted text**, or a **URL**.
2. The server replies straight away and processes the source in the background: it pulls out the text, splits it into overlapping chunks, embeds each chunk with Gemini and stores the vectors in Qdrant.
3. A cheaper Gemini model writes a short **title and summary** for the source.
4. Once the source shows **Ready**, you can chat with it. Your question is embedded, the 5 closest chunks are pulled from Qdrant, and the chat model answers using only those excerpts. If the answer is not there, it says so.
5. The answer streams back over **Server-Sent Events**, and the whole conversation is saved per source.

## Features

- **Six source types** (`pdf`, `docx`, `csv`, `txt`, `text`, `url`) behind one loader that TypeScript checks for missing cases.
- **Grounded answers.** The system prompt limits the model to the retrieved excerpts. The last 6 messages are sent along so follow-up questions work.
- **Streaming chat.** Tokens arrive over SSE and the client reveals them smoothly with a `requestAnimationFrame` loop, so bursts of text don't jump.
- **Background ingestion** with a `processing → ready / failed` status. The sources list polls every 2.5 seconds while anything is still processing. A failed source keeps its error message and its partial vectors are cleaned up.
- **Smarter chunking.** A custom splitter breaks text by paragraph, then sentence, then word, into ~1,000-character chunks with ~150 characters of overlap.
- **CSV rows as sentences.** Each row is turned into `column: value` pairs, which embeds better than raw CSV.
- **Per-user isolation.** Every vector carries `userId` and `sourceId`, and every search filters on both.
- **Auth** with bcrypt-hashed passwords and a 7-day JWT (HS256, signed with `jose`) in an httpOnly cookie. The cookie is `SameSite=Lax` locally and `SameSite=None; Secure` in production so the frontend and API can live on different domains.
- **Abuse protection in production:** 300 requests per 15 minutes per IP, 20 auth attempts per 15 minutes per IP, and a limit of 50 AI operations (adding a source or asking a question) per user per day. All three are switched off in development.
- **Three-pane workspace:** sources on the left, the document's title and summary in the middle, chat on the right. The chat pane can be resized by dragging (double-click resets it), and on mobile the panes become tabs.
- **Light and dark themes**, markdown answers with tables and copyable code blocks.

## Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, TanStack Query, Zustand, React Router 7, react-markdown + remark-gfm, sonner, lucide-react |
| **Backend** | Node.js 24, TypeScript (ESM), Express 5, Zod 4, jose, bcryptjs, helmet, cors, express-rate-limit, multer, pino |
| **Parsing** | unpdf (PDF), mammoth (DOCX), papaparse (CSV), cheerio (web pages) |
| **Data** | MongoDB with Mongoose (users, sources, messages, usage), Qdrant (vectors) |
| **AI** | Gemini through its OpenAI-compatible endpoint using the `openai` SDK: `gemini-embedding-001` at 768 dimensions, `gemini-3.1-flash-lite` for chat, `gemini-2.5-flash-lite` for titles and summaries (all configurable) |
| **Build** | tsx (dev), tsup (server build), Vite (client build) |

## Architecture

```mermaid
flowchart LR
  UI[React client] -- REST + cookie --> API[Express API]
  UI -- POST /chat, SSE stream --> API
  API --> Mongo[(MongoDB<br/>users, sources,<br/>messages, usage)]
  API -- ingest: load, chunk --> EMB[Gemini embeddings]
  EMB --> Q[(Qdrant<br/>768-dim, cosine)]
  API -- chat: embed question --> EMB
  API -- top 5 chunks --> Q
  API -- excerpts + history --> LLM[Gemini chat model]
  LLM -- tokens --> API
```

When the server starts it connects to MongoDB and creates the Qdrant collection if it doesn't exist yet, with keyword indexes on `userId` and `sourceId`.

## API

All routes are under `/api/v1`. Everything except health and auth needs the session cookie.

| Method | Route | What it does |
|---|---|---|
| GET | `/health` | Health check (not rate limited) |
| POST | `/auth/register` | Create an account and set the cookie |
| POST | `/auth/login` | Log in and set the cookie |
| POST | `/auth/logout` | Clear the cookie |
| GET | `/auth/me` | Current user |
| GET | `/sources` | List your sources, newest first |
| GET | `/sources/:id` | One source |
| POST | `/sources/upload` | Upload a file (form field `file`, max 10 MB) |
| POST | `/sources/text` | Add pasted text (`{ content }`, max 100,000 characters) |
| POST | `/sources/url` | Add a web page (`{ url }`) |
| DELETE | `/sources/:id` | Delete a source, its vectors and its messages |
| GET | `/sources/:id/messages` | Chat history for a source |
| POST | `/sources/:id/chat` | Ask a question (`{ question }`, max 2,000 characters). Replies with an SSE stream of `data: {"token": …}` events, then `event: done` or `event: error` |

Creating a source returns `202 Accepted` right away; poll the source to see when it is ready.

## Project structure

```
VectorMind/
├── client/                    # React + Vite frontend
│   └── src/
│       ├── components/        # chat, sources, content panel, markdown, layout, ui primitives
│       ├── hooks/             # useAuth, useSources (with polling), useChat (streaming)
│       ├── lib/               # axios client, fetch-based SSE reader, shared types
│       ├── pages/             # AuthPage, HomePage (three-pane workspace)
│       └── stores/            # Zustand: auth user, theme
└── server/                    # Express API
    └── src/
        ├── config/            # Zod-checked env, constants (chunk size, top-k, limits)
        ├── db/                # MongoDB connection
        ├── lib/
        │   ├── loaders/       # pdf, docx, csv, url → plain text
        │   ├── chunking/      # recursive text splitter
        │   ├── llm/           # Gemini client, embeddings, chat (normal + streaming)
        │   └── vector/        # Qdrant collection, upsert, search, delete
        ├── middleware/        # auth, validation, upload, rate limits, AI quota, errors
        ├── models/            # User, Source, Message, UsageLog
        ├── modules/           # auth, sources, chat (routes, controller, service, schema)
        ├── scripts/smoke.ts   # end-to-end check of Gemini + Qdrant
        └── utils/             # ApiError, ApiResponse, JWT, logger
```

## Getting started

### Prerequisites

- Node.js 24 or newer
- A [Gemini API key](https://aistudio.google.com)
- A MongoDB database (for example a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster)
- A Qdrant database (for example a free [Qdrant Cloud](https://cloud.qdrant.io) cluster)

### 1. Backend

```bash
cd server
cp .env.example .env      # then fill in the values below
npm install
npm run dev               # http://localhost:8080
```

Optional: check that your Gemini and Qdrant keys work before using the app. This embeds two sentences, stores and searches them in Qdrant, asks the chat model for a one-word reply, then deletes the test data.

```bash
npx tsx src/scripts/smoke.ts
```

### 2. Frontend

The client has no `.env.example`, so create `client/.env` yourself:

```bash
cd client
echo "VITE_API_URL=http://localhost:8080/api/v1" > .env
npm install
npm run dev               # http://localhost:5173
```

Open http://localhost:5173, create an account and add a source.

## Environment variables

### Server (`server/.env`)

The server checks these with Zod on startup and exits with a clear message if one is missing or wrong.

| Variable | Required | Default | Description |
|---|---|---|---|
| `NODE_ENV` | no | `development` | `development`, `production` or `test`. Rate limits, the AI quota and secure cookies only switch on in `production`. |
| `PORT` | no | `8080` | Port the API listens on |
| `CLIENT_URL` | no | `http://localhost:5173` | Frontend origin allowed by CORS |
| `MONGODB_URI` | yes | | MongoDB connection string |
| `JWT_SECRET` | yes | | Secret for signing session tokens (at least 16 characters) |
| `GEMINI_API_KEY` | yes | | Gemini API key |
| `GEMINI_BASE_URL` | no | Gemini's OpenAI-compatible URL | Base URL for the `openai` SDK |
| `GEMINI_CHAT_MODEL` | no | `gemini-3.1-flash-lite` | Model that answers questions |
| `GEMINI_SUMMARY_MODEL` | no | `gemini-2.5-flash-lite` | Model that writes titles and summaries |
| `GEMINI_EMBEDDING_MODEL` | no | `gemini-embedding-001` | Embedding model |
| `EMBEDDING_DIMENSIONS` | no | `768` | Vector size. Must match the Qdrant collection, so change it before the collection is first created. |
| `QDRANT_URL` | yes | | Qdrant cluster URL |
| `QDRANT_API_KEY` | yes | | Qdrant API key |
| `QDRANT_COLLECTION` | no | `notebooklm_chunks` | Collection name |

### Client (`client/.env`)

| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the API, including `/api/v1` |

## Scripts

**Server**

| Script | What it does |
|---|---|
| `npm run dev` | Start the API with hot reload (tsx watch) |
| `npm run build` | Bundle to `dist/` with tsup |
| `npm start` | Run the built server |
| `npm run typecheck` | Type-check without building |

**Client**

| Script | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Deploying

The code is ready for the frontend and API to run on different domains:

- Set `NODE_ENV=production` on the server. This turns on secure cross-site cookies, rate limits, the daily AI quota and `trust proxy` for running behind a host's proxy.
- Set `CLIENT_URL` to the deployed frontend's URL, and `VITE_API_URL` in the frontend build to the deployed API's URL plus `/api/v1`.
- Build the server with `npm run build` and start it with `npm start`.

## Good to know

- You chat with **one source at a time**; questions don't search across all your sources.
- Text from any source is cut to the first **100,000 characters** before chunking.
- Ingestion runs inside the API process. If the server restarts while a source is processing, that source stays in `processing`.
- Web pages are fetched with a plain request (15-second timeout) and `<script>`, `<nav>`, `<header>`, `<footer>` and similar tags are dropped. Pages that build their content with JavaScript may come back mostly empty.
- The URL loader doesn't block private or internal addresses yet, which is worth adding before opening the app to the public.
- There is no automated test suite yet; `server/src/scripts/smoke.ts` is the only check.

## Author

Built by [Aditya Jolly](https://github.com/AdityaJollyy).
