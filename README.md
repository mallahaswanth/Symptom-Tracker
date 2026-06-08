# 🤰 CareBridge — NHS Pregnancy Care Webapp

A pregnancy care webapp for NHS GP-referred patients, providing appointment tracking, health device integration, and an AI-powered chatbot answering queries from NHS guidance.

## Features (v1)

| Feature | Description |
|---------|-------------|
| 🔐 **Login & Password Reset** | NHS-branded authentication with password reset via email |
| 🏠 **Welcome Dashboard** | Personalised greeting, pregnancy week tracker, rotating mood-boosting lines & facts |
| ⌚ **Healthcare Devices** | Mock device integration (smartwatch, BP monitor, etc.) with simulated readings |
| 📅 **Calendar** | Monthly calendar with NHS antenatal appointment schedule, colour-coded by status |
| ✅ **Tasks Panel** | Sidebar widget showing next appointment, upcoming, pending & completed |
| 💬 **RAG Chatbot** | Answers pregnancy queries using NHS guidance with source attribution |

## Tech Stack

- **Backend**: Django 5 + Django REST Framework
- **Frontend**: Django Templates + Tailwind CSS + HTMX
- **Database**: SQLite (dev) / PostgreSQL (prod) + ChromaDB (vector store)
- **RAG**: sentence-transformers (`all-MiniLM-L6-v2`) + BeautifulSoup scraping

## Quick Start

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run migrations
python manage.py migrate

# 4. Seed demo data
python manage.py seed_data

# 5. Build RAG knowledge base (scrapes NHS pages)
python manage.py build_knowledge_base

# 6. Start the server
python manage.py runserver
```

Then open http://127.0.0.1:8000/ and login with:
- **Username**: `jane`
- **NHS Number**: `1234567890`
- **Password**: `demo1234`

## Project Structure

```
├── accounts/          # Patient auth model, login, password reset
├── dashboard/         # Welcome page, mood line service
├── appointments/      # NHS timeline generator, calendar, tasks panel
├── devices/           # Healthcare device mock integration
├── chatbot/           # Chat interface & message storage
├── rag/               # RAG pipeline (scraper → chunker → embedder → retriever → generator)
├── careapp/           # Django project config
├── templates/         # Shared base template
└── static/css/        # NHS-branded stylesheet
```

## Key Management Commands

| Command | Description |
|---------|-------------|
| `python manage.py seed_data` | Create demo patient with appointments and mock devices |
| `python manage.py build_knowledge_base` | Scrape NHS pages and build ChromaDB vector store |

## RAG Pipeline

1. **Scrape** — Fetches 6 NHS pregnancy care sections via BeautifulSoup
2. **Chunk** — Splits into ~500-char chunks with 50-char overlap
3. **Embed** — Generates vectors using `all-MiniLM-L6-v2` sentence-transformers
4. **Store** — Saves to ChromaDB persistent collection
5. **Retrieve** — Cosine similarity search (top-5 chunks)
6. **Generate** — Template-based answer with patient context + NHS source links

## Switching to PostgreSQL

Uncomment the database lines in `.env`:
```
DB_NAME=carebridge
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
```

## License

Internal NHS project — not for public distribution without NHS approval.
