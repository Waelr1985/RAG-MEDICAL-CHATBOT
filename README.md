# RAG Medical Chatbot

A Retrieval-Augmented Generation (RAG) chatbot for medical Q&A. It indexes PDFs with Hugging Face embeddings into a FAISS vector store and answers questions via a LangChain RetrievalQA chain backed by a Groq LLM. A minimal Flask UI provides a chat-like interface.

![Workflow](work%20flow.jpg)

## Features

- PDF ingestion with chunking and FAISS indexing
- Sentence-transformers embeddings (`all-MiniLM-L6-v2`)
- RetrievalQA with custom concise medical prompt (2–3 lines)
- Groq LLM (`llama-3.1-8b-instant`) via LangChain
- Flask UI with session-based chat history
- CI/CD pipeline: Jenkins → Trivy scan → AWS ECR → AWS App Runner

## How It Works

1. PDFs in `data/` are loaded and split into overlapping text chunks.
2. Chunks are embedded using Hugging Face sentence-transformers.
3. A FAISS index is saved to `vectorstore/db_faiss`.
4. At query time, the retriever fetches the most relevant chunk(s).
5. A constrained prompt asks the LLM to answer in 2–3 lines using only the retrieved context.
6. Flask renders the answer and retains the chat in session.

## Repository Structure

```
.
├─ app/
│  ├─ application.py             # Flask app entrypoint and routes
│  ├─ components/
│  │  ├─ data_loader.py          # Orchestrates PDF → chunks → FAISS save
│  │  ├─ embeddings.py           # Loads HF sentence-transformers embeddings
│  │  ├─ llm.py                  # Groq Chat LLM loader
│  │  ├─ pdf_loader.py           # Directory/PDF loader + text splitting
│  │  ├─ retriever.py            # RetrievalQA chain with custom prompt
│  │  └─ vector_store.py         # Load/save FAISS vectorstore
│  ├─ common/
│  │  ├─ custom_exception.py     # Consistent error messages with context
│  │  └─ logger.py               # File logger to logs/log_YYYY-MM-DD.log
│  ├─ config/
│  │  └─ config.py               # Paths, chunk params, env vars
│  └─ templates/
│     └─ index.html              # Minimal chat UI (Flask/Jinja)
├─ custom_jenkins/
│  └─ Dockerfile                 # Jenkins LTS + Docker engine (DinD)
├─ data/
│  └─ The_GALE_ENCYCLOPEDIA_of_MEDICINE_SECOND.pdf  # Example PDF
├─ vectorstore/
│  └─ db_faiss/                  # FAISS index (index.faiss/index.pkl)
├─ Jenkinsfile                   # CI pipeline: build→scan→push→deploy
├─ Dockerfile                    # App container (Flask on :5000)
├─ requirements.txt              # Python dependencies
├─ setup.py                      # Editable install config
├─ FULL_DOCUMENTATION.md         # Expanded Jenkins/AWS setup guide
├─ .gitignore                    # Ignore venv, logs, secrets, etc.
└─ work flow.jpg                 # Project workflow diagram
```

## Requirements

- Python 3.10+
- Groq API key (`GROQ_API_KEY`)
- Optional: Hugging Face token (`HF_TOKEN`) if needed for rate-limited model pulls

## Setup (Local)

1. Create and activate a virtual environment.
2. Install the project in editable mode:

```bash
pip install -e .
```

3. Set environment variables (e.g., in `.env` loaded by `python-dotenv`):

```env
GROQ_API_KEY=your_groq_api_key
# HF_TOKEN=your_huggingface_token  # optional
```

## Build the Vector Store

Place your PDFs in `data/`, then run:

```bash
python app/components/data_loader.py
```

This creates/updates the FAISS index at `vectorstore/db_faiss`.

## Run the App (Local)

```bash
python app/application.py
```

Open http://localhost:5000 and start asking medical questions.

## Docker

Build the image:

```bash
docker build -t rag-medical-chatbot:latest .
```

Run the container (ensure the vectorstore exists, or mount data and build inside):

```bash
docker run --rm -p 5000:5000 \
  -e GROQ_API_KEY=your_groq_api_key \
  rag-medical-chatbot:latest
```

Optional: to build the vectorstore inside the container, you can mount `data/` and a writable `vectorstore/` volume, then run the loader once:

```bash
docker run --rm -it \
  -e GROQ_API_KEY=your_groq_api_key \
  -v %cd%/data:/app/data \
  -v %cd%/vectorstore:/app/vectorstore \
  rag-medical-chatbot:latest \
  python app/components/data_loader.py
```

## CI/CD with Jenkins → AWS ECR → AWS App Runner

This repository contains a `Jenkinsfile` that:
- Clones the GitHub repository with a stored credential (`github-token`).
- Builds the Docker image and scans it with Trivy (artifact: `trivy-report.json`).
- Pushes the image to AWS ECR.
- Triggers a deployment on an existing AWS App Runner service.

Prerequisites:
- Jenkins running with Docker engine access (see `custom_jenkins/Dockerfile`).
- Jenkins credentials:
  - `github-token`: GitHub Personal Access Token (repo access).
  - `aws-token`: AWS credentials with ECR/App Runner permissions.
- AWS resources:
  - ECR repository (`ECR_REPO` in Jenkinsfile env block).
  - App Runner service created and connected to that ECR repo (`SERVICE_NAME`).
- Environment variables at deploy time:
  - App Runner service must provide `GROQ_API_KEY` to the container (via App Runner env vars).

Pipeline stages (high-level):
- Clone → Build+Scan+Push to ECR → Start App Runner deployment

For detailed step-by-step Jenkins/AWS setup, see `FULL_DOCUMENTATION.md`.

## Configuration

- `app/config/config.py`:
  - `DB_FAISS_PATH`: `vectorstore/db_faiss`
  - `DATA_PATH`: `data/`
  - `CHUNK_SIZE`: `500` and `CHUNK_OVERLAP`: `50`
  - `GROQ_API_KEY`, `HF_TOKEN`: read from environment

Tuning tips:
- Increase `CHUNK_SIZE` for longer context; increase `CHUNK_OVERLAP` for better continuity.
- Adjust retriever `k` in `app/components/retriever.py` (default `k=1`) for higher recall.

## Troubleshooting

- Empty/poor answers: ensure the FAISS index exists and contains your domain PDFs; try increasing retriever `k`.
- Missing `GROQ_API_KEY`: the LLM will fail to initialize; verify env var locally or in your deployment platform.
- FAISS load errors: confirm `vectorstore/db_faiss` exists and is readable by the process.
- Docker builds fail: ensure internet access for dependency installation; rebuild with `--no-cache` if necessary.
- Jenkins lacks Docker access: confirm the Jenkins container has `docker` group membership and the Docker socket volume.

## Known Limitations

- Answers are restricted to 2–3 lines; adjust prompt if needed.
- `k=1` retrieval may be too sparse for broad questions.
- Source citations are disabled (`return_source_documents=False`).
- Garbled characters in `templates/index.html` title are cosmetic (encoding artifact).

## Future Improvements

- Return and display source passages with citations.
- Multi-chunk synthesis and better prompt engineering for coherence.
- Streaming responses in the UI.
- Evaluation harness for retrieval/answer quality.
- Auth, rate limiting, and audit logging for production use.
- Optional on-disk cache/versioning of vector stores per corpus.

---

For end-to-end platform setup (Jenkins, GitHub token, AWS, Trivy), see `FULL_DOCUMENTATION.md`.

