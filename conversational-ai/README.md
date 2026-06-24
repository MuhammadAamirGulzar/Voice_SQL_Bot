# VoxAI Conversational AI Service

This service provides conversational intelligence for VoxAI Data Copilot through a local Ollama runtime. It is designed for low-latency responses, context-aware replies, and fallback handling when preferred models are unavailable.

## Capabilities

- Local LLM inference through Ollama.
- Multi-model support with runtime switching.
- Context-aware chat processing.
- Health and model status endpoints.

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Start Ollama and pull models

```bash
ollama serve
ollama pull llama3.2:1b
ollama pull phi3:mini
```

### 3. Run the service

```bash
python3 app.py
```

Default URL: http://localhost:5004

## API Endpoints

- POST /chat
- GET /status
- GET /models
- POST /switch-model

Example chat request:

```json
{
  "message": "Explain SQL joins",
  "context": [
    {"content": "What is a relational database?", "sender": "user"}
  ]
}
```

## Configuration

Update app.py:

```python
OLLAMA_BASE_URL = "http://localhost:11434"
DEFAULT_MODEL = "llama3.2:1b"
FALLBACK_MODEL = "phi3:mini"
```

## Operations

- Check service status: curl http://localhost:5004/status
- List available models: curl http://localhost:5004/models
- Verify Ollama models: ollama list

## Maintainer

muhammadaamirgulzar