# CV Matcher - Linkrs Morocco

CV Matcher is a recruitment application for extracting structured candidate profiles,
matching them with Dutch-speaking roles, and managing the shortlist and placement
pipeline.

The application combines document ingestion, OCR, LLM-based CV parsing, semantic
vector search, and recruiter workflow management in one web application.

## Project layout

```text
api/       FastAPI routes, authentication, templates, and recruiter views
db/        PostgreSQL connection, schema, repositories, and storage
extract/   CV parsing, structured schemas, and LLM integrations
ingest/    PDF, DOCX, and image text extraction
jobs/      Job parsing and job schemas
match/     Embeddings, semantic search, reranking, and match storage
ui/        Optional Streamlit dashboard
pipeline.py  Command-line CV ingestion entry point
```

## Features

- Candidate CV upload for PDF, DOCX, JPG, JPEG, and PNG files
- Text extraction and OCR for scanned CVs
- Structured CV parsing through OpenRouter
- PostgreSQL storage with pgvector embeddings
- Semantic candidate/job matching and LLM reranking
- Candidate, recruiter, and placement views
- Private original-CV storage through Supabase Storage

## Requirements

- Python 3.12
- PostgreSQL with the `pgvector` extension
- Tesseract OCR
- OpenRouter API key
- Supabase project for Google authentication and optional CV file storage

## Local setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create an environment file:

   ```bash
   cp .env.example .env
   ```

4. Fill in `.env`, generate a session secret with:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(48))"
   ```

5. Initialize PostgreSQL:

   ```bash
   python db/init_db.py
   ```

6. Start the web application:

   ```bash
   uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
   ```

Open `http://127.0.0.1:8000`.

## Supabase setup

Create a private Storage bucket named `cv-file`. Configure Google as a Supabase Auth
provider and set the Supabase callback URL to:

```text
http://127.0.0.1:8000/auth/callback
```

For production, use the public HTTPS URL and set `APP_BASE_URL` accordingly.

## Docker

```bash
docker build -t cv-matcher .
docker run --env-file .env -p 8000:8000 cv-matcher
```

Initialize the database once, either by running `python db/init_db.py` locally or
by executing it against the same `DATABASE_URL` from the application environment.

## Main commands

```bash
python pipeline.py path/to/cv.pdf
python db/init_db.py
python db/database.py
python ingest/extractor.py path/to/cv.pdf
python match/embeddings.py
python match/rerank.py CANDIDATE_ID --top 3
```
