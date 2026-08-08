# UI Interfaces for Local AI

> User interfaces, web apps, and chat interfaces for local models.

## Table of Contents

- [Web Interfaces](#web-interfaces)
  - [Open WebUI](#open-webui)
  - [Gradio](#gradio)
  - [Streamlit](#streamlit)
- [Desktop Applications](#desktop-applications)
- [Browser Extensions](#browser-extensions)
- [Chat Bots](#chat-bots)
- [Templates & Frameworks](#templates--frameworks)

---

## Web Interfaces

### Open WebUI

**ChatGPT-like interface for Ollama**

[Website](https://openwebui.com) | [GitHub](https://github.com/open-webui/open-webui) | [Documentation](https://docs.openwebui.com)

#### Overview

Open WebUI (formerly Ollama WebUI) provides a polished, feature-rich web interface that rivals ChatGPT's UI.

#### Features

- **ChatGPT-like UI**: Familiar, intuitive interface
- **Conversation History**: Full chat persistence
- **Model Management**: Switch models, manage downloads
- **RAG Support**: Upload and chat with documents
- **Multi-user**: User accounts and access control
- **Voice**: Speech-to-text and text-to-speech
- **Plugins**: Extensible functionality

#### Installation

```bash
# Docker (recommended)
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main

# With bundled Ollama
docker run -d -p 3000:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:ollama
```

#### Configuration

```bash
# Environment variables
OLLAMA_BASE_URL=http://host.docker.internal:11434
WEBUI_AUTH=true
ENABLE_RAG_WEB_SEARCH=true
```

#### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 5GB | 20GB+ |
| Docker | 20.10+ | Latest |

#### Pricing

**Free and Open Source** (MIT License)

---

### Gradio

**Build UIs for machine learning models**

[Website](https://gradio.app) | [GitHub](https://github.com/gradio-app/gradio) | [Documentation](https://gradio.app/docs)

#### Overview

Gradio makes it easy to create web interfaces for AI models with just a few lines of Python.

#### Features

- **Quick Prototyping**: Build UIs in minutes
- **Many Components**: Chat, file upload, audio, video
- **Sharing**: Temporary public URLs
- **Theming**: Customizable appearance
- **API**: Auto-generated REST API
- **Queueing**: Handle concurrent users

#### Installation

```bash
pip install gradio
```

#### Quick Start - Chat Interface

```python
import gradio as gr
import requests

def chat(message, history):
    # Call Ollama
    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": "llama3.2",
            "prompt": message,
            "stream": False
        }
    )
    return response.json()["response"]

# Create chat interface
demo = gr.ChatInterface(
    fn=chat,
    title="Local AI Chat",
    description="Chat with Llama 3.2 running locally"
)

demo.launch()
```

#### Advanced Example

```python
import gradio as gr

def process_file(file, question):
    # Process uploaded file and answer question
    content = file.read().decode()
    # ... RAG logic here
    return answer

with gr.Blocks() as demo:
    gr.Markdown("# Document Q&A")

    with gr.Row():
        with gr.Column():
            file_input = gr.File(label="Upload Document")
            question = gr.Textbox(label="Your Question")
            submit = gr.Button("Ask")

        with gr.Column():
            output = gr.Textbox(label="Answer")

    submit.click(
        fn=process_file,
        inputs=[file_input, question],
        outputs=output
    )

demo.launch()
```

#### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 1GB | 4GB+ |
| Python | 3.8+ | 3.10+ |

#### Pricing

**Free and Open Source** (Apache 2.0)

---

### Streamlit

**Build data apps in Python**

[Website](https://streamlit.io) | [GitHub](https://github.com/streamlit/streamlit) | [Documentation](https://docs.streamlit.io)

#### Overview

Streamlit is a Python framework for building interactive data applications with minimal code.

#### Features

- **Simple API**: Intuitive Python functions
- **Live Reload**: Changes reflect immediately
- **Components**: Chat, charts, forms, media
- **State Management**: Session state built-in
- **Caching**: Efficient data handling
- **Deployment**: Easy cloud deployment

#### Installation

```bash
pip install streamlit
```

#### Quick Start - Chat App

```python
import streamlit as st
import requests

st.title("Local AI Chat")

# Initialize chat history
if "messages" not in st.session_state:
    st.session_state.messages = []

# Display chat history
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# Chat input
if prompt := st.chat_input("What would you like to know?"):
    # Add user message
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)

    # Get AI response
    with st.chat_message("assistant"):
        response = requests.post(
            "http://localhost:11434/api/generate",
            json={"model": "llama3.2", "prompt": prompt, "stream": False}
        )
        answer = response.json()["response"]
        st.markdown(answer)

    st.session_state.messages.append({"role": "assistant", "content": answer})
```

#### RAG App Example

```python
import streamlit as st
import chromadb
from sentence_transformers import SentenceTransformer

st.title("Document Q&A")

# Sidebar for document upload
with st.sidebar:
    uploaded_file = st.file_uploader("Upload Document", type=["txt", "pdf"])
    if uploaded_file:
        # Process and index document
        st.success("Document indexed!")

# Main chat interface
query = st.text_input("Ask a question about your document")
if query:
    # Retrieve and generate answer
    answer = rag_query(query)
    st.write(answer)
```

#### Run

```bash
streamlit run app.py
```

#### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 1GB | 4GB+ |
| Python | 3.8+ | 3.10+ |

#### Pricing

**Free and Open Source** (Apache 2.0)

---

## Desktop Applications

### Orkas

**Local-first desktop AI workforce with local model endpoint support**

[GitHub](https://github.com/Orkas-AI/Orkas)

#### Overview

Orkas is an open-source desktop application where a Commander turns goals into plans and coordinates specialist agents through one chat. Conversations, files, agent configuration, project history, and knowledge material are stored locally by default.

#### Local Model Path

- **Compatible endpoints**: Connect an OpenAI-compatible local model endpoint.
- **Multi-agent workflow**: Coordinate specialist agents in parallel or sequence from the desktop UI.
- **Cross-platform**: Packaged releases are available for macOS and Windows; Linux can run from source.
- **Provider choice**: Remote model providers are optional rather than required for the local-model path.

#### Boundary

Orkas is local-first, not exclusively offline. Requests sent to an optional remote model provider follow that provider's data path; a local model runtime and model weights must be installed separately for offline inference.

#### Pricing

**Free and Open Source** (MIT License)

---

### Electron Templates

Build cross-platform desktop apps with local AI:

```javascript
// main.js - Electron app with Ollama
const { app, BrowserWindow } = require('electron');
const { exec } = require('child_process');

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      nodeIntegration: true
    }
  });

  win.loadFile('index.html');
}

// Start Ollama when app starts
app.whenReady().then(() => {
  exec('ollama serve');
  createWindow();
});
```

### Tauri Templates

Lighter alternative to Electron:

```rust
// src-tauri/src/main.rs
use tauri::Manager;

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![chat])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}

#[tauri::command]
async fn chat(message: String) -> String {
    // Call local Ollama
    let response = reqwest::Client::new()
        .post("http://localhost:11434/api/generate")
        .json(&serde_json::json!({
            "model": "llama3.2",
            "prompt": message
        }))
        .send()
        .await
        .unwrap();

    // Parse and return response
    response.text().await.unwrap()
}
```

---

## Browser Extensions

### Building Local AI Extensions

```javascript
// manifest.json
{
  "manifest_version": 3,
  "name": "Local AI Assistant",
  "permissions": ["activeTab", "storage"],
  "host_permissions": ["http://localhost:11434/*"]
}

// background.js
chrome.action.onClicked.addListener(async (tab) => {
  const response = await fetch('http://localhost:11434/api/generate', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      model: 'llama3.2',
      prompt: 'Summarize this page'
    })
  });

  const result = await response.json();
  // Display result
});
```

### Available Extensions

- **Page Assist**: Chat with web pages using local LLM
- **Ollama for Chrome**: Quick access to Ollama models
- **LLM Sidebar**: Side panel for local AI chat

---

## Chat Bots

### Discord Bot

```python
import discord
import requests

bot = discord.Bot()

@bot.slash_command(name="ask", description="Ask the local AI")
async def ask(ctx, question: str):
    await ctx.defer()

    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": "llama3.2",
            "prompt": question,
            "stream": False
        }
    )

    answer = response.json()["response"]
    await ctx.respond(answer[:2000])  # Discord limit

bot.run("YOUR_BOT_TOKEN")
```

### Telegram Bot

```python
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters
import requests

async def chat(update: Update, context):
    message = update.message.text

    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": "llama3.2",
            "prompt": message,
            "stream": False
        }
    )

    answer = response.json()["response"]
    await update.message.reply_text(answer)

app = Application.builder().token("YOUR_BOT_TOKEN").build()
app.add_handler(MessageHandler(filters.TEXT, chat))
app.run_polling()
```

### Slack Bot

```python
from slack_bolt import App
import requests

app = App(token="xoxb-your-token")

@app.message("")
def handle_message(message, say):
    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": "llama3.2",
            "prompt": message["text"],
            "stream": False
        }
    )

    say(response.json()["response"])

app.start(port=3000)
```

---

## Templates & Frameworks

### React + Vite Template

```bash
# Create project
npm create vite@latest my-ai-app -- --template react-ts
cd my-ai-app
npm install

# Install dependencies
npm install axios
```

```typescript
// src/App.tsx
import { useState } from 'react';
import axios from 'axios';

function App() {
  const [input, setInput] = useState('');
  const [messages, setMessages] = useState<{role: string, content: string}[]>([]);

  const sendMessage = async () => {
    setMessages([...messages, { role: 'user', content: input }]);

    const response = await axios.post('http://localhost:11434/api/generate', {
      model: 'llama3.2',
      prompt: input,
      stream: false
    });

    setMessages(prev => [...prev, {
      role: 'assistant',
      content: response.data.response
    }]);
    setInput('');
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((msg, i) => (
          <div key={i} className={msg.role}>{msg.content}</div>
        ))}
      </div>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        onKeyPress={e => e.key === 'Enter' && sendMessage()}
      />
    </div>
  );
}
```

### Next.js Template

```typescript
// app/api/chat/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const { message } = await req.json();

  const response = await fetch('http://localhost:11434/api/generate', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      model: 'llama3.2',
      prompt: message,
      stream: false
    })
  });

  const data = await response.json();
  return NextResponse.json({ response: data.response });
}
```

### FastAPI Backend

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import requests

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.post("/chat")
async def chat(message: str):
    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": "llama3.2",
            "prompt": message,
            "stream": False
        }
    )
    return {"response": response.json()["response"]}
```

---

## Comparison Table

| Interface | Type | Ease of Use | Customization | Best For |
|-----------|------|-------------|---------------|----------|
| Open WebUI | Web App | ⭐⭐⭐⭐⭐ | Medium | End users |
| Gradio | Python UI | ⭐⭐⭐⭐⭐ | High | Prototypes |
| Streamlit | Python App | ⭐⭐⭐⭐⭐ | High | Data apps |
| React/Next.js | Framework | ⭐⭐⭐ | Very High | Production apps |
| Electron | Desktop | ⭐⭐⭐ | Very High | Desktop apps |
| Discord Bot | Chat Bot | ⭐⭐⭐⭐ | Medium | Communities |

---

## Quick Start Recommendations

### For End Users
**Open WebUI** - Polished, ready-to-use ChatGPT alternative

### For Developers (Prototyping)
**Gradio or Streamlit** - Quick UI with Python

### For Production Apps
**Next.js or React** - Full control, scalable

### For Desktop
**Tauri or Electron** - Cross-platform distribution

### For Teams
**Discord/Slack Bot** - Easy team access

---

[Back to Main README](../README.md)
