# VoxAI Data Copilot Quick Start

This guide helps you launch all platform services quickly for local development.

## Prerequisites

- Node.js 18+
- Python 3.8+
- Ollama
- Git

## 1. Clone and Enter the Repository

```bash
git clone https://github.com/MuhammadAamirGulzar/Voice_SQL_Bot.git
cd Voice_SQL_Bot
```

## 2. Configure Environment Variables

Create backend/.env and set required values:

```env
URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
FIREBASE_PROJECT_ID=your_firebase_project_id
PORT=3001
```

## 3. Start Ollama and Pull Models

```bash
ollama serve
ollama pull llama3.2:1b
ollama pull phi3:mini
```

## 4. Start All Services

```bash
./start-all-services.sh
```

## 5. Access Endpoints

- Main App: http://localhost:3000
- Backend API: http://localhost:3001
- Conversational AI: http://localhost:5004
- Text-to-SQL: http://localhost:5000
- Whisper API: http://localhost:5001
- Text-to-Title: http://localhost:5002

## Stop Services

```bash
./stop-all-services.sh
```

## Health Check

```bash
./check-status.sh
```

## Service Map

- frontend (3000): Web application
- backend (3001): API and authentication
- conversational-ai (5004): Chat assistant
- Text-to-Sql (5000): SQL generation service
- whisper-api (5001): Speech-to-text service
- text-to-title (5002): Title generation service
- Ollama (11434): Local LLM runtime

## Maintainer

muhammadaamirgulzar