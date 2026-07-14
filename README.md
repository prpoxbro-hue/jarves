# JARVIS Desktop AI Assistant

JARVIS is a futuristic desktop AI assistant built with Python, FastAPI, and Electron.

## Features
- Natural conversation with Gemini API
- Persistent chat memory in SQLite
- Voice interaction support
- File and folder management
- Desktop automation and application control
- Browser, VS Code, and terminal control
- System monitoring
- Futuristic desktop UI

## Quick Start

### 1. Create Python environment
```bash
cd Jarvis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Gemini API
Set your Gemini API key:
```bash
setx GEMINI_API_KEY "your-key"
```

### 3. Start backend
```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001
```

### 4. Start Electron UI
```bash
npm install
npm start
```

## Security
Sensitive actions such as deletion, shutdown, restart, terminal execution, and registry changes require confirmation.
