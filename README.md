# TaskPilot — AI Project Management Chat Module

**TaskPilot** is an AI-powered project management assistant with a **chat-based GUI**, **task management**, **priority scoring engine**, and **progress tracking dashboard**. Built for the AI App Dev competition.

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![Flask](https://img.shields.io/badge/Flask-3.0-green)

## Features

| Requirement | Implementation |
|-------------|----------------|
| Chat-based interface | Natural-language AI assistant panel |
| Task management | Full CRUD task board with search & filters |
| Priority scoring (AI logic) | Multi-factor algorithm: deadlines, keywords, status, effort |
| Progress dashboard | Completion %, status bars, priority queue, donut chart |
| Team collaboration | 0/8 team slots (matches competition idea board) |
| Localhost | Runs at `http://127.0.0.1:5000` |

### AI Assistant Commands (examples)

- `add task Fix login bug urgent due tomorrow`
- `top priorities`
- `dashboard`
- `mark task 2 as done`
- `why is task 3 high priority`

### OpenAI (optional — richer AI chat)

1. Open `.env` in the project folder  
2. Get an API key from https://platform.openai.com/api-keys  
3. Set:
   ```
   OPENAI_API_KEY=sk-your-key-here
   OPENAI_MODEL=gpt-4o-mini
   ```
4. Restart the server: `python run.py`  
5. In the app, the AI panel shows **GPT** (green) instead of **Built-in**

Task commands (`add task`, `top priorities`, `dashboard`, etc.) work **without** OpenAI.

## Project Structure

```
├── app/
│   ├── __init__.py       # Flask app factory
│   ├── ai_engine.py      # Priority scoring + chat AI
│   ├── database.py       # SQLite schema
│   ├── routes.py         # REST API + pages
│   ├── tasks.py          # Task/team/chat services
│   ├── static/           # CSS, JavaScript
│   └── templates/        # HTML GUI
├── docs/
│   └── ARCHITECTURE.md
├── .env.example
├── requirements.txt
├── run.py                # Entry point
└── README.md
```

## Requirements

- Python 3.10 or newer
- pip

## Setup & Run (localhost)

### Windows (PowerShell)

```powershell
cd "D:\competiton project 2026"
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python run.py
```

### WSL Kali Linux (recommended)

```bash
# From Windows, open Kali terminal:
wsl -d kali-linux

# Or inside Kali:
cd "/mnt/d/competiton project 2026"
chmod +x scripts/*.sh
./scripts/run-kali.sh
```

Open your browser:

- **Login:** http://127.0.0.1:5000/login/
- **App dashboard:** http://127.0.0.1:5000/

Sign in with any email/password (demo), or set `DEMO_EMAIL` / `DEMO_PASSWORD` in `.env`.

Click **Demo Data** to load sample tasks for your 5-minute demo recording.

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `FLASK_SECRET_KEY` | Session secret | (required in production) |
| `FLASK_HOST` | Bind address | `127.0.0.1` |
| `FLASK_PORT` | Port | `5000` |
| `FLASK_DEBUG` | Debug mode | `true` |
| `OPENAI_API_KEY` | Optional GPT enhancement | empty |
| `OPENAI_MODEL` | OpenAI model name | `gpt-4o-mini` |

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Main GUI |
| GET/POST | `/api/tasks` | List / create tasks |
| PATCH/DELETE | `/api/tasks/<id>` | Update / delete |
| POST | `/api/chat` | AI chat message |
| GET | `/api/dashboard` | Progress stats |
| POST | `/api/seed-demo` | Load demo tasks |
| GET/POST | `/api/team` | Team members (max 8) |

## 5-Minute Demo Script (for judges)

1. **Intro (30s):** Problem — teams need AI help prioritizing tasks and tracking progress.
2. **Chat (1.5 min):** Create task via chat, ask `top priorities`, `dashboard`.
3. **Task board (1 min):** Show priority pills, AI Suggest Deadlines, edit task.
4. **Dashboard (1 min):** Completion chart, priority queue, status breakdown.
5. **Team tab (30s):** Add members, show 0/8 → N/8 occupied.
6. **Tech (30s):** Mention priority algorithm factors + optional OpenAI + SQLite persistence.

## Version Control

Initialize Git and push before final submission (4:00–5:00 PM):

```bash
git init
git add .
git commit -m "AI Project Management Chat Module - competition submission"
git remote add origin <your-github-repo-url>
git push -u origin main
```

## Documentation

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for system design and priority algorithm details.

## License

Built for educational competition use by the participating team.
