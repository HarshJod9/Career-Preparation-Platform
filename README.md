# CareerAI Prototype

CareerAI includes account creation and login, the dashboard, PDF resume storage and text extraction, keyword-based skill identification, target role selection, a skill-gap view, a personalized four-week career roadmap with saved progress, a retrieval-augmented career assistant, and AI interview practice. AI uses local Ollama models; no paid API key is needed. Resume files, extracted text, interview history, roadmap progress, and RAG vectors are stored in PostgreSQL.

## Start the project

Requirements: Node.js/npm and Docker Desktop with Docker Compose.

1. Start PostgreSQL, the API, and the local AI service from the project root:

   ```powershell
   docker compose up --build
   ```

   The first run downloads the Docker services. The API docs are at <http://localhost:8000/docs>; its health endpoint is <http://localhost:8000/api/health>.

2. In a second terminal, download the two local AI models once:

   ```powershell
   docker compose exec ollama ollama pull llama3.2:1b
   docker compose exec ollama ollama pull nomic-embed-text
   ```

   The model files are kept in a Docker volume for future runs. The chat model is about 1.3 GB and the embedding model about 274 MB.

3. In a third terminal, install and start the frontend:

   ```powershell
   npm install
   npm run dev
   ```

4. Open <http://localhost:5173> and register an account. Use at least 8 characters for the password.

To stop the services, press Ctrl+C in the frontend and Compose terminals. `docker compose down` stops containers and keeps the local database and model volumes. `docker compose down -v` also deletes those saved volumes.

For anything beyond a local demo, set unique `POSTGRES_PASSWORD` and `JWT_SECRET` values in a `.env` file before starting Compose. Do not commit real secrets.

## Evaluator demo flow

1. Register or log in, then upload a text-based PDF resume.
2. Set a target role on Overview and show the extracted skills and skill-gap comparison.
3. Open Career roadmap, review the four-week plan, and mark a milestone complete to show saved progress.
4. Ask the AI assistant a resume/role question and point out its retrieved source names.
5. Start an interview practice session, answer a question, and show its feedback and saved session history.
6. Open <http://localhost:8000/docs> to show the FastAPI endpoints and backend.

For a live presentation, use a sample resume without personal or confidential information. Resume text and interview answers are sent to the local Ollama container on this computer; model prompts are not sent to a paid cloud API. Model downloads require an internet connection once. Local response speed depends on your computer.

### Local AI models

Compose starts a local Ollama container and stores downloaded models in `careerai-ollama`. Defaults are the smaller `llama3.2:1b` chat model and `nomic-embed-text` for embeddings. Assistant text streams into the page as it is generated; both models stay warm for 20 minutes after use, and prompts are kept short to reduce CPU work. To select a different Ollama model, set `RAG_CHAT_MODEL` or `RAG_EMBEDDING_MODEL` in a root `.env` file and pull the matching model with `docker compose exec ollama ollama pull <model-name>`. Local model inference has no per-request API fee. See the [Ollama Windows/Docker quickstart](https://docs.ollama.com/quickstart), [chat API](https://docs.ollama.com/api/chat), [embedding API](https://docs.ollama.com/api/embed), and the [Llama 3.2 1B model page](https://ollama.com/library/llama3.2:1b).

Upload a text-based resume or ask a RAG question to index an already saved resume. The first assistant question creates the shared role-guide embeddings. Vectors are stored as JSON in PostgreSQL and ranked in the API, which is suitable for a small demo dataset, not large-scale vector search.

## Team ownership and delivered work

These are the project responsibilities from the team brief, mapped to this implementation so each member can review and own their part.

| Member | Responsibility | Work represented here |
| --- | --- | --- |
| Harsh | React UI | Landing and auth screens, dashboard, resume, skill-gap and roadmap pages, interview practice and assistant screens, API integration, and responsive styling (`src/`). |
| Ayush | FastAPI and PostgreSQL | Registration/login, token sessions, profile and resume APIs, roadmap progress, RAG and interview endpoints, per-user persistence, and database models (`backend/app/main.py`). |
| Madhukar | Resume/skill analysis, RAG, and interview AI | Text-based PDF extraction, deterministic skill identification, starter role requirements, skill-gap response, resume chunking, embeddings, retrieval, and interview question generation and evaluation. |
| Pravesh | Local service/container foundation | Docker Compose setup for the API, PostgreSQL, and Ollama (`docker-compose.yml`, `backend/Dockerfile`), dependency and runtime configuration. Coding execution, STT, and TTS remain future work. |

## Phase boundary

Coding execution, speech-to-text, and text-to-speech remain future work. PDF analysis reads selectable text; scanned-PDF OCR is not included. Roadmap content uses a starter role/skill profile, and interview feedback is an AI-generated practice aid, not a hiring assessment. Passwords are hashed and API requests use bearer tokens, but the sample Docker secrets must be replaced before sharing or deployment. The schema is created automatically for local development; production migrations, deployment hardening, password reset, and email verification are not included.
