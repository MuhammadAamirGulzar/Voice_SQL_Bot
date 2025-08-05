# 🎤 VoxAI - Voice-to-SQL Query Generation Platform

https://drive.google.com/file/d/1g-uqa4oj_hpdntiRZzPyT72iSyJUbxin/view?usp=sharing

VoxAI is a comprehensive AI-powered platform that converts voice commands into SQL queries, featuring a modern web interface, intelligent conversational AI, and multiple specialized microservices.

## 🌟 Features

- **🎙️ Voice-to-Text**: Convert spoken commands to text using OpenAI Whisper
- **🤖 Text-to-SQL**: Transform natural language into executable SQL queries
- **💬 Conversational AI**: Intelligent chat capabilities using local LLM models
- **📝 Text-to-Title**: Generate meaningful titles from text content
- **🔐 User Authentication**: Secure user management with Firebase
- **🗄️ Database Integration**: Support for multiple database connections
- **📱 Modern UI**: Responsive React/Next.js frontend with beautiful animations
- **🔄 Real-time Processing**: Live voice recording and instant query generation

## 🏗️ Architecture

VoxAI consists of 6 main services:

```
VoxAI Platform
├── 🖥️  Frontend (Next.js/React)
├── 🔧 Backend (Node.js/Express)
├── 🤖 Conversational AI (Python/Flask + Ollama)
├── 🔤 Text-to-SQL (Python/Flask + Transformers)
├── 📝 Text-to-Title (Python/Flask + Transformers)
└── 🎙️ Whisper API (Python/Flask + OpenAI Whisper)
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ and npm
- **Python** 3.8+ and pip
- **Git**
- **8GB+ RAM** (for AI models)
- **10GB+ free disk space**

### 1. Clone the Repository

```bash
git clone 
cd 
```

### 2. Setup Environment Variables

Create `.env` files in the `backend/` directory:

```bash
# backend/.env
URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
FIREBASE_PROJECT_ID=your_firebase_project_id
```

### 4. Setup AI Services

#### Install Ollama (for Conversational AI)
```bash
# macOS
brew install ollama
# or
curl -fsSL https://ollama.com/install.sh | sh

# Start Ollama
ollama serve &

# Install AI models
ollama pull llama3.2:1b
ollama pull phi3:mini
```

#### Download AI Models

The Text-to-SQL and Text-to-Title services require pre-trained models. These will be downloaded automatically on first run or you can download them manually.

### 5. Start All Services

Open terminal windows and run:

```bash
# Terminal 1: Ollama (if not already running)
ollama serve

# Terminal 2: Backend API
cd backend
npm start

# Terminal 3: Frontend
cd frontend
npm run dev

# Terminal 4: Conversational AI
cd conversational-ai
python app.py

# Terminal 5: Text-to-SQL Service
cd Text-to-Sql
python app.py

# Terminal 6: Whisper API
cd whisper-api
python app.py

# Terminal 7: Text-to-Title Service
cd text-to-title
python app.py
```

### 6. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **Conversational AI**: http://localhost:5004
- **Text-to-SQL**: http://localhost:5000
- **Whisper API**: http://localhost:5001
- **Text-to-Title**: http://localhost:5002

## 🛠️ Development Setup

### Setting up Development Environment

1. **Install development tools**:
   ```bash
   # Install nodemon for backend development
   cd backend
   npm install -g nodemon
   
   # Install development dependencies
   npm install --save-dev
   ```

2. **Run in development mode**:
   ```bash
   # Backend with hot reload
   cd backend
   npm run dev
   
   # Frontend with hot reload
   cd frontend
   npm run dev
   ```

### Database Setup

1. **MongoDB**: Set up MongoDB Atlas or local MongoDB instance
2. **Firebase**: Configure Firebase project for authentication
3. **SQL Databases**: Configure connections for SQL query testing

## 🔧 Configuration

### Backend Configuration
Edit `backend/.env`:
```env
URI=mongodb://localhost:27017/voxai
JWT_SECRET=your-super-secret-jwt-key
PORT=3001
FIREBASE_PROJECT_ID=your-firebase-project
```

### AI Services Configuration

#### Conversational AI
Edit `conversational-ai/app.py`:
```python
DEFAULT_MODEL = "llama3.2:1b"
FALLBACK_MODEL = "phi3:mini"
OLLAMA_BASE_URL = "http://localhost:11434"
```

#### Text-to-SQL
The service automatically handles schema validation and relationship detection.

#### Whisper API
Configure audio processing settings in `whisper-api/app.py`:
```python
model = whisper.load_model("medium")  # Options: tiny, base, small, medium, large
```

## 📊 System Requirements

### Minimum Requirements
- **RAM**: 8GB
- **Storage**: 10GB free space
- **CPU**: 4 cores
- **OS**: macOS 10.15+, Ubuntu 18.04+, Windows 10+

### Recommended Requirements
- **RAM**: 16GB+
- **Storage**: 20GB+ free space
- **CPU**: 8 cores
- **GPU**: Optional (for faster AI inference)
- **OS**: macOS 12+, Ubuntu 20.04+, Windows 11


## 🚀 Deployment

### Production Deployment

1. **Environment Setup**:
   ```bash
   # Set production environment variables
   export NODE_ENV=production
   export FLASK_ENV=production
   ```

2. **Build Applications**:
   ```bash
   # Build frontend
   cd frontend
   npm run build
   
   # Start production services
   npm start
   ```

3. **Process Management**:
   ```bash
   # Using PM2 for Node.js services
   npm install -g pm2
   pm2 start ecosystem.config.js
   
   # Using supervisord for Python services
   sudo apt install supervisor
   ```

### Docker Deployment

```bash
# Build and run with Docker Compose
docker-compose up -d
```

## 🔒 Security

- **Authentication**: JWT-based authentication with Firebase
- **Data Privacy**: All AI processing happens locally
- **Input Validation**: Comprehensive input sanitization
- **Rate Limiting**: API rate limiting implemented
- **CORS**: Properly configured CORS policies

## 🐛 Troubleshooting

### Common Issues

1. **Ollama not starting**:
   ```bash
   # Check if port is in use
   lsof -i :11434
   # Restart Ollama
   pkill ollama && ollama serve
   ```

2. **Python dependency issues**:
   ```bash
   # Create virtual environment
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or
   venv\Scripts\activate  # Windows
   pip install -r requirements.txt
   ```

3. **Node.js module issues**:
   ```bash
   # Clear npm cache
   npm cache clean --force
   # Delete node_modules and reinstall
   rm -rf node_modules package-lock.json
   npm install
   ```

4. **AI model loading issues**:
   ```bash
   # Check available models
   ollama list
   # Re-download model
   ollama pull llama3.2:1b
   ```

## 📝 License

This project is licensed under the MIT License.

## 🎉 Acknowledgments

- **OpenAI Whisper** for speech recognition
- **Ollama** for local AI model serving
- **Hugging Face Transformers** for NLP models
- **Next.js** and **React** for the frontend framework
- **Firebase** for authentication services

