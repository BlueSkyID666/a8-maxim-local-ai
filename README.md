# Awesome Local AI Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> A curated list of 50+ local AI tools, models, and utilities for running AI completely offline on your own hardware.

## Table of Contents

- [What are Local AI Tools?](#what-are-local-ai-tools)
- [Benefits of Running AI Locally](#benefits-of-running-ai-locally)
- [Ecosystem Overview](#ecosystem-overview)
- [Quick Start](#quick-start)
- [Platform-Specific Guides](#platform-specific-guides)
- [Top Tools at a Glance](#top-tools-at-a-glance)
- [Documentation](#documentation)
- [Contributing](#contributing)

---

## What are Local AI Tools?

Local AI tools are software applications and utilities that allow you to run artificial intelligence models entirely on your own computer or local network, without sending data to external cloud services. These tools include:

- **LLM Runtimes**: Software to run large language models locally (Ollama, LM Studio, etc.)
- **Vector Databases**: Local storage for embeddings and semantic search (ChromaDB, Milvus)
- **RAG Systems**: Retrieval-Augmented Generation for document Q&A (AnythingLLM, LocalGPT)
- **Development Tools**: AI-powered coding assistants that run offline
- **Knowledge Bases**: Personal knowledge management with AI capabilities
- **User Interfaces**: Web UIs, desktop apps, and chat interfaces for local models

---

## Benefits of Running AI Locally

### Privacy & Data Control

- **Complete Data Privacy**: Your prompts, documents, and conversations never leave your machine
- **No Data Collection**: No telemetry or usage tracking by third parties
- **Compliance Ready**: Meet GDPR, HIPAA, and other regulatory requirements
- **Sensitive Data Processing**: Safely analyze confidential documents

### Cost Savings

- **No API Fees**: Eliminate per-token or per-request charges
- **Unlimited Usage**: Run as many queries as your hardware allows
- **No Subscription Costs**: One-time hardware investment vs. recurring fees
- **Predictable Costs**: No surprise bills from heavy usage

### Offline Capability

- **No Internet Required**: Work in air-gapped environments
- **Always Available**: No service outages or API downtime
- **Low Latency**: No network round-trip delays
- **Consistent Performance**: Not affected by server load

### Customization & Control

- **Model Selection**: Choose the exact model for your use case
- **Fine-tuning**: Train models on your specific data
- **System Prompts**: Full control over model behavior
- **Integration Flexibility**: Connect with any local application

---

## Ecosystem Overview

```
+-------------------------------------------------------------------+
|                    LOCAL AI ECOSYSTEM                             |
+-------------------------------------------------------------------+
|                                                                   |
|  +-------------+  +-------------+  +-------------+                |
|  |   Models    |  |  Runtimes   |  |    UIs      |                |
|  +-------------+  +-------------+  +-------------+                |
|  | Llama 3.2   |  | Ollama      |  | Open WebUI  |                |
|  | Mistral     |  | LM Studio   |  | Gradio      |                |
|  | DeepSeek    |  | LocalAI     |  | Streamlit   |                |
|  | Qwen        |  | Jan         |  | Desktop     |                |
|  | Phi         |  | GPT4All     |  | Apps        |                |
|  +-------------+  +-------------+  +-------------+                |
|                                                                   |
|  +-------------+  +-------------+  +-------------+                |
|  |  Vector DB  |  |    RAG      |  |  Dev Tools  |                |
|  +-------------+  +-------------+  +-------------+                |
|  | ChromaDB    |  | AnythingLLM |  | Interpreter |                |
|  | Milvus      |  | LocalGPT    |  | Aider       |                |
|  | Weaviate    |  | LlamaIndex  |  | Cline       |                |
|  | pgvector    |  | Haystack    |  | OpenHands   |                |
|  +-------------+  +-------------+  +-------------+                |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## Quick Start

### Fastest Setup (5 minutes)

The quickest way to get started with local AI is using **Ollama**:

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download from https://ollama.com/download
```

```bash
# Start Ollama service
ollama serve

# Pull and run a model
ollama run llama3.2

# Or try a smaller model for limited hardware
ollama run phi3
```

### Add a Web Interface

```bash
# Install Open WebUI for a ChatGPT-like experience
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

Visit `http://localhost:3000` for a full-featured chat interface.

### Document Q&A Setup

```bash
# Install AnythingLLM for document chat
docker pull mintplexlabs/anythingllm
docker run -d -p 3001:3001 \
  -v anythingllm:/app/server/storage \
  mintplexlabs/anythingllm
```

---

## Platform-Specific Guides

### macOS

**Recommended Stack:**
- **Runtime**: Ollama (native Apple Silicon support)
- **UI**: Jan or LM Studio
- **Vector DB**: ChromaDB
- **RAG**: AnythingLLM

```bash
# Complete macOS setup
brew install ollama
brew install --cask lm-studio
pip install chromadb
```

**Apple Silicon Optimization:**
- Models run on Metal GPU acceleration
- 8GB RAM: 7B models with 4-bit quantization
- 16GB RAM: 13B models comfortably
- 32GB+ RAM: 30B+ models possible

### Windows

**Recommended Stack:**
- **Runtime**: LM Studio (best GUI experience)
- **UI**: Open WebUI via Docker Desktop
- **Vector DB**: Milvus or ChromaDB
- **RAG**: LocalGPT

```powershell
# Install with winget
winget install Ollama.Ollama
winget install Docker.DockerDesktop

# Or download LM Studio from https://lmstudio.ai
```

**NVIDIA GPU Setup:**
- Install CUDA Toolkit 12.x
- Install cuDNN 8.x
- Set `CUDA_PATH` environment variable

### Linux

**Recommended Stack:**
- **Runtime**: Ollama or LocalAI (Docker)
- **UI**: Open WebUI
- **Vector DB**: Milvus (best performance)
- **RAG**: LlamaIndex with custom setup

```bash
# Complete Linux setup
curl -fsSL https://ollama.com/install.sh | sh

# Docker stack
docker-compose -f local-ai-stack.yml up -d
```

**GPU Acceleration:**
- NVIDIA: Install nvidia-container-toolkit
- AMD: Use ROCm containers

---

## Top Tools at a Glance

### LLM Runtimes

| Tool | Best For | Setup Difficulty | GPU Support |
|------|----------|------------------|-------------|
| [Ollama](docs/LOCAL-LLM-RUNTIMES.md#ollama) | Quick start, CLI users | Easy | Yes |
| [LM Studio](docs/LOCAL-LLM-RUNTIMES.md#lm-studio) | GUI, model discovery | Easy | Yes |
| [LocalAI](docs/LOCAL-LLM-RUNTIMES.md#localai) | API compatibility | Medium | Yes |
| [Jan](docs/LOCAL-LLM-RUNTIMES.md#jan) | Desktop replacement | Easy | Yes |
| [GPT4All](docs/LOCAL-LLM-RUNTIMES.md#gpt4all) | Beginners | Easy | Partial |

### Vector Databases

| Tool | Best For | Performance | Ease of Use |
|------|----------|-------------|-------------|
| [ChromaDB](docs/VECTOR-DATABASES.md#chromadb) | Getting started | Good | Excellent |
| [Milvus](docs/VECTOR-DATABASES.md#milvus) | Production scale | Excellent | Medium |
| [pgvector](docs/VECTOR-DATABASES.md#postgres--pgvector) | Existing Postgres | Good | Good |

### RAG Systems

| Tool | Best For | Local Models | Document Types |
|------|----------|--------------|----------------|
| [AnythingLLM](docs/RAG-TOOLS.md#anythingllm) | All-in-one solution | All | Many |
| [LocalGPT](docs/RAG-TOOLS.md#localgpt) | Privacy-focused | HuggingFace | PDF, TXT |
| [LlamaIndex](docs/RAG-TOOLS.md#llamaindex) | Custom pipelines | All | All |

### Development Tools

| Tool | Best For | Integration | Local Models |
|------|----------|-------------|--------------|
| [Open Interpreter](docs/DEVELOPMENT-TOOLS.md#open-interpreter) | Code execution | Terminal | Ollama, LM Studio |
| [Aider](docs/DEVELOPMENT-TOOLS.md#aider) | Pair programming | Git | Ollama, LocalAI |
| [Cline](docs/DEVELOPMENT-TOOLS.md#cline--roo) | VS Code users | VS Code | All |

---

## Documentation

Detailed guides for each category:

| Guide | Description |
|-------|-------------|
| [LOCAL-LLM-RUNTIMES.md](docs/LOCAL-LLM-RUNTIMES.md) | Detailed runtime comparisons |
| [VECTOR-DATABASES.md](docs/VECTOR-DATABASES.md) | Local vector storage options |
| [RAG-TOOLS.md](docs/RAG-TOOLS.md) | Document Q&A systems |
| [DEVELOPMENT-TOOLS.md](docs/DEVELOPMENT-TOOLS.md) | AI coding assistants |
| [KNOWLEDGE-STORAGE.md](docs/KNOWLEDGE-STORAGE.md) | Memory and knowledge bases |
| [UI-INTERFACES.md](docs/UI-INTERFACES.md) | User interfaces and apps |
| [ORCHESTRATION.md](docs/ORCHESTRATION.md) | Workflow automation |
| [MODELS-GUIDE.md](docs/MODELS-GUIDE.md) | Model selection and optimization |
| [SETUP-GUIDES.md](docs/SETUP-GUIDES.md) | Platform-specific installation |
| [PRIVACY-SECURITY.md](docs/PRIVACY-SECURITY.md) | Security best practices |
| [PERFORMANCE-OPTIMIZATION.md](docs/PERFORMANCE-OPTIMIZATION.md) | Speed and memory tips |
| [EXAMPLES.md](docs/EXAMPLES.md) | Real-world implementations |
| [AWESOME-LISTS.md](docs/AWESOME-LISTS.md) | Community resources |

---

## Minimum System Requirements

### CPU-Only (Minimum)
- **CPU**: 4+ cores, AVX2 support
- **RAM**: 8GB (16GB recommended)
- **Storage**: 20GB+ SSD
- **Model Size**: 3B-7B parameters

### GPU-Accelerated (Recommended)
- **GPU**: 6GB+ VRAM (NVIDIA/AMD/Apple Silicon)
- **RAM**: 16GB+ system memory
- **Storage**: 50GB+ SSD
- **Model Size**: 7B-30B parameters

### High-Performance
- **GPU**: 24GB+ VRAM
- **RAM**: 32GB+ system memory
- **Storage**: 200GB+ NVMe SSD
- **Model Size**: 30B-70B parameters

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ways to Contribute

- Add new tools or update existing entries
- Improve documentation and guides
- Share your local AI setup examples
- Report issues or suggest improvements
- Translate documentation

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- All the amazing open-source projects that make local AI possible
- The community members who contribute to this list
- Model creators who release weights for local use

---

**Star this repo** if you find it useful! Your support helps others discover local AI tools.

[Back to Top](#awesome-local-ai-tools)
