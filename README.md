# VoxAI Data Copilot

VoxAI Data Copilot is a multi-service AI platform that converts natural voice or text input into production-ready SQL workflows. It combines speech recognition, LLM-assisted SQL generation, conversational guidance, and a modern web application for end-to-end data operations.

## Product Highlights

- Voice-to-query workflow powered by Whisper-based transcription.
- Natural-language SQL generation with schema-aware processing.
- Conversational assistant for database exploration and follow-up prompts.
- Secure user authentication and profile management.
- Modular architecture with independent AI microservices.
- Real-time UI with integrated query and response streams.

## Architecture

```text
VoxAI Data Copilot
|- frontend            (Next.js + React)
|- backend             (Node.js + Express)
|- conversational-ai   (Flask + Ollama)
|- Text-to-Sql         (Flask + Transformers)
|- text-to-title       (Flask + Transformers)
`- whisper-api         (Flask + OpenAI Whisper)
```

## Quick Start

### Prerequisites

- Node.js 18+
- Python 3.8+
- Git
- Ollama
- 8 GB RAM minimum (16 GB recommended)

### 1. Clone

```bash
git clone https://github.com/MuhammadAamirGulzar/Voice_SQL_Bot.git
cd Voice_SQL_Bot
```

### 2. Configure Backend Environment

Create backend/.env:

```env
URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
FIREBASE_PROJECT_ID=your_firebase_project_id
PORT=3001
```

### 3. Start Ollama and Required Models

```bash
ollama serve
ollama pull llama3.2:1b
ollama pull phi3:mini
```

### 4. Start Platform Services

Use the helper scripts:

```bash
./start-all-services.sh
```

Or run services manually from each folder.

### 5. Open the Platform

- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- Conversational AI: http://localhost:5004
- Text-to-SQL: http://localhost:5000
- Whisper API: http://localhost:5001
- Text-to-Title: http://localhost:5002

## Configuration

### Backend

Key configuration values live in backend/.env.

### Conversational AI

Update conversational-ai/app.py to adjust model strategy:

```python
DEFAULT_MODEL = "llama3.2:1b"
FALLBACK_MODEL = "phi3:mini"
OLLAMA_BASE_URL = "http://localhost:11434"
```

### Whisper API

Set transcription model in whisper-api/app.py:

```python
model = whisper.load_model("medium")
```

## Deployment Notes

- Frontend can be built with npm run build in frontend.
- Node and Python services should be managed with process supervisors in production.
- Ensure all secrets are injected via environment variables.

## Security

- Token-based authentication and protected routes.
- Input validation on API boundaries.
- Local-first AI processing for privacy-sensitive workloads.

## License

This repository uses the PolyForm Noncommercial License 1.0.0. Commercial use is not permitted.

## Maintainer

- muhammadaamirgulzar

