# Voice Note

Speak a note in the browser and get it transcribed, summarized, tagged and filed automatically. Then ask questions across all your notes in plain English.

## Features

- **Speech to text in the browser** with the Web Speech API (no transcription key needed)
- **Automatic summary, tags and folder** (Work, Personal, Ideas, Health, Finance, General) from one Gemini call that returns structured JSON
- **Ask your notes:** a question box that answers only from your saved notes and says so when the answer isn't there
- **Folder tabs** to browse notes, and delete for cleanup
- Notes stored locally in SQLite

## Stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, axios |
| Backend | FastAPI, SQLite, Pydantic |
| LLM | Google Gemini (`gemini-2.0-flash-lite`) |

## API

| Method | Route | Does |
|---|---|---|
| `POST` | `/notes` | Save a transcribed note, with summary, tags and folder |
| `GET` | `/notes` | List notes |
| `DELETE` | `/notes/{id}` | Delete a note |
| `POST` | `/ask` | Answer a question from your notes |

## Run locally

```bash
# backend
cd backend
pip install fastapi uvicorn google-genai python-dotenv
echo "GEMINI_API_KEY=your_key_here" > .env
uvicorn main:app --reload

# frontend (new terminal)
cd frontend
npm install
npm run dev        # http://localhost:5173
```

Speech recognition works in Chrome and Edge.
