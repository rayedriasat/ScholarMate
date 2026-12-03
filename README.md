<div align="center">

<img src="frontend/assets/scholarmate_logo.png" alt="ScholarMate logo" width="110">

# ScholarMate

**An offline-first AI research workspace built on your own Google Drive.**

Read, annotate, scan and discuss your papers, and ask questions across your whole library with retrieval-augmented generation (RAG). Your files stay in *your* Drive.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.12-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Pinecone](https://img.shields.io/badge/Vector%20DB-Pinecone-000000)](https://www.pinecone.io)
[![Platforms](https://img.shields.io/badge/platforms-Web%20%C2%B7%20Android%20%C2%B7%20Windows-informational)](#run-the-app)

**[Live web app](https://scholarmate.northsouth.app)** · **[API docs](https://api-scholarmate.northsouth.app/docs)** · **[Prebuilt APK and Windows build](https://drive.google.com/drive/u/5/folders/1KdOQt7_gGBRBcxs2OPsXatOpzClblLIM)**

</div>

---

## Why ScholarMate?

Research tools usually make you choose: a cloud service that locks your library into its own storage, or a local PDF reader with no search, AI or collaboration. ScholarMate takes neither route:

- **You own the files.** Every document lives in your Google Drive. ScholarMate stores only metadata, annotations and search indexes.
- **It works offline.** A local Drift (SQLite) cache keeps browsing, reading, annotating and note-taking available without a connection, and syncs once you are back online.
- **AI that knows your library.** Documents are chunked, embedded and indexed so you can chat with one paper or with your whole collection, with answers grounded in retrieved passages.
- **Built for teams.** Share files with roles, annotate together in real time, and see who else is reading.

## Features

| Area | What you can do |
|---|---|
| **Library** | Browse and organise Drive folders, tag documents, advanced metadata search, split-view reading |
| **Reading** | High-performance PDF viewer, Markdown editor and viewer, read-aloud (TTS) |
| **Annotation** | Highlights, underlines, comments and freehand drawing, synced across devices |
| **Capture** | Camera document scanner with OCR (Tesseract on-device, server OCR as a fallback) and structured text extraction |
| **AI assistant** | Chat with a single file or the full library (RAG), notebook studio, auto-generated flashcards and quizzes, citation generator |
| **Collaboration** | Viewer and editor roles, public view-only links, live annotation sync and presence via Supabase Realtime |
| **Platform** | One Flutter codebase for Web, Android and Windows; pluggable AI providers with bring-your-own API keys |

## Architecture

```mermaid
flowchart LR
  subgraph Client["Flutter client (Web · Android · Windows)"]
    UI[Screens & widgets] --> SVC[Services]
    SVC --> DRIFT[(Drift / SQLite<br/>offline cache)]
    SVC --> OCRL[On-device OCR<br/>Tesseract]
  end

  SVC -- "Drive API" --> GD[(Google Drive<br/>user-owned files)]
  SVC -- "REST" --> API
  SVC -- "Realtime channels" --> SB

  subgraph Backend["FastAPI backend"]
    API[Routers: auth, drive, annotations,<br/>ocr, ai, search, sharing, ...] --> RAG[RAG indexer & query service]
    RAG --> EMB[bge-small-en-v1.5<br/>embeddings]
    RAG --> PC[(Pinecone<br/>vector index)]
    API --> LLM[LLM provider layer<br/>Groq · OpenAI · Anthropic · ...]
  end

  API --> SB[(Supabase<br/>Postgres + RLS + Realtime)]
```

**RAG pipeline.** PDFs are extracted page by page, split into ~400-character chunks with LangChain text splitters, embedded with a locally bundled `bge-small-en-v1.5` model, and upserted to Pinecone with per-user filters. At query time the top-k chunks for the selected documents are retrieved and passed to the configured LLM, and the answer is returned with its sources.

**Offline-first sync.** The client treats its local Drift database as the working copy. Changes made offline (annotations, notes, tags) are queued and reconciled with Supabase when connectivity returns.

## Tech stack

| Layer | Technologies |
|---|---|
| Client | Flutter, Provider, Drift, Syncfusion PDF viewer, pdfx, flutter_tts, camera and Tesseract OCR, supabase_flutter |
| Backend | FastAPI, uv, LangChain, sentence-transformers, Pinecone, pypdf, pytesseract, cryptography (Fernet) |
| AI providers | Groq (default), OpenAI, Anthropic and others through a provider abstraction |
| Data and infrastructure | Supabase Postgres with row-level security and Realtime, Google Drive API, Docker, Render and Defang deploy configs |

## Getting started

### Prerequisites

- Flutter SDK 3.x and Python 3.12+ with [uv](https://docs.astral.sh/uv/)
- A Google Cloud project with the Drive API and OAuth credentials (web, Android)
- A Supabase project (free tier works) and a Pinecone index
- An LLM API key (a free Groq key is enough)
- For Android builds: the JDK bundled with Android Studio

### 1. Backend

```bash
cd backend
cp ../backend.env.template .env      # fill in Supabase, Google OAuth, Pinecone and LLM keys
# Generate the token-encryption key:
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
uv sync
uv run run.py                        # http://localhost:8000  (Swagger UI at /docs)
```

Create the database with [`backend/schema_exports/scholarmate_schema.sql`](backend/schema_exports/scholarmate_schema.sql) in the Supabase SQL editor, then enable Realtime on the collaboration tables.

### 2. Frontend

```bash
cd frontend
cp dart_defines.json.template dart_defines.json   # Google client IDs, backend URL, Supabase URL and anon key
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

### Run the app

```bash
flutter run -d chrome --web-port=8001 --dart-define-from-file=dart_defines.json   # Web
flutter run -d windows --dart-define-from-file=dart_defines.json                  # Windows
adb reverse tcp:8000 tcp:8000 && flutter run --dart-define-from-file=dart_defines.json   # Android against a local backend
```

### Build for release

```bash
flutter build web --release --dart-define-from-file=dart_defines.json
flutter build apk --release --dart-define-from-file=dart_defines.json
```

Need the Android SHA-1 for Google OAuth? Run `./gradlew signingReport` inside `frontend/android`.

## Repository layout

```text
ScholarMate/
├── frontend/                 Flutter client
│   └── lib/
│       ├── database/         Drift schema (offline cache, notebooks, chat)
│       ├── services/         Drive, sync, annotations, AI chat, OCR, realtime, TTS
│       ├── screens/          PDF workspace, notebook studio, scanner, search, ...
│       └── widgets/
├── backend/                  FastAPI service
│   ├── app/routers/          REST endpoints, one module per domain
│   ├── app/services/         RAG indexer and query, Pinecone, Drive, OCR, encryption
│   ├── models/               Bundled bge-small-en-v1.5 embedding model
│   └── schema_exports/       Supabase SQL schema
└── .kiro/specs/              Requirements, design and task specs (incl. offline RAG)
```

## Security

- OAuth refresh tokens and user API keys are encrypted at rest (Fernet).
- Supabase row-level security scopes every row to its owner and collaborators.
- Documents never leave Google Drive; the backend keeps only derived data (metadata, annotations, embeddings).

## Roadmap

- [ ] Fully on-device RAG (local embeddings and a quantised LLM) for AI chat without a connection; the design is in [`.kiro/specs/offline-rag`](.kiro/specs/offline-rag/design.md)
- [ ] iOS and macOS builds
- [ ] Broader automated test coverage for sync and collaboration

## Team

Built at North South University by:

- **Rayed Riasat Rabbi** ([@rayedriasat](https://github.com/rayedriasat)): project lead
- **Barshon Basak** ([@barshon-basak](https://github.com/barshon-basak))
- **Jawadul Karim Tanzim** ([@tanzim12911](https://github.com/tanzim12911))
- [@MezbahSaif](https://github.com/MezbahSaif)

## Acknowledgements

Built with [Flutter](https://flutter.dev), [FastAPI](https://fastapi.tiangolo.com), [Supabase](https://supabase.com), [Pinecone](https://www.pinecone.io), [LangChain](https://www.langchain.com) and the [BAAI bge](https://huggingface.co/BAAI/bge-small-en-v1.5) embedding models.
