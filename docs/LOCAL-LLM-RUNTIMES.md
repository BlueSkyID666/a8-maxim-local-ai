# Local LLM Runtimes

> Complete guide to running Large Language Models on your local hardware.

## Table of Contents

- [Ollama](#ollama)
- [LM Studio](#lm-studio)
- [text-generation-webui](#text-generation-webui)
- [GPT4All](#gpt4all)
- [LocalAI](#localai)
- [Jan](#jan)
- [Haplo AI](#haplo-ai)
- [Msty](#msty)
- [Comparison Table](#comparison-table)

---

## Ollama

**The most user-friendly way to run LLMs locally**

[Website](https://ollama.com) | [GitHub](https://github.com/ollama/ollama) | [Documentation](https://github.com/ollama/ollama/blob/main/docs/README.md)

### Overview

Ollama makes running local LLMs as simple as running a single command. With support for 100+ models and one-line setup, it's the go-to choice for developers and enthusiasts alike.

### Features

- **One-line Installation**: `curl -fsSL https://ollama.com/install.sh | sh`
- **100+ Pre-configured Models**: Llama, Mistral, Gemma, Phi, and more
- **OpenAI-compatible API**: Drop-in replacement for OpenAI calls
- **Model Customization**: Create custom models with Modelfiles
- **GPU Acceleration**: Automatic detection for NVIDIA, AMD, and Apple Silicon
- **Memory Efficient**: Automatic model quantization and context management

### Installation

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows (PowerShell)
winget install Ollama.Ollama
```

### Quick Start

```bash
# Start the service
ollama serve

# Run a model
ollama run llama3.2

# List available models
ollama list

# Pull a specific model
ollama pull mistral

# Create custom model
ollama create my-model -f Modelfile
```

### API Usage

```python
import requests

response = requests.post('http://localhost:11434/api/generate', json={
    'model': 'llama3.2',
    'prompt': 'Explain quantum computing in simple terms'
})
print(response.json()['response'])
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| GPU VRAM | 4GB | 8GB+ |
| CPU | AVX2 support | Modern multi-core |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Easiest setup of any local LLM tool
- Excellent documentation and community
- Active development with frequent updates
- Great model library with one-command downloads
- Seamless API compatibility

**Cons:**
- Less GUI-oriented (primarily CLI)
- Limited model customization compared to some tools
- No built-in chat interface (need external UI)

---

## LM Studio

**Discover, download, and run local LLMs with a beautiful GUI**

[Website](https://lmstudio.ai) | [Documentation](https://lmstudio.ai/docs)

### Overview

LM Studio provides a polished desktop application for discovering, downloading, and running local LLMs. Its intuitive interface makes it perfect for users who prefer GUI over command line.

### Features

- **Model Discovery**: Built-in browser for HuggingFace models
- **Drag-and-Drop**: Easy model file management
- **Chat Interface**: Built-in chat UI with conversation history
- **Local Server**: OpenAI-compatible API server
- **Hardware Detection**: Automatic GPU/CPU optimization
- **Quantization Options**: Choose precision levels for your hardware

### Installation

1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Run the installer
3. Launch and start downloading models

### Quick Start

1. Open LM Studio
2. Go to **Discover** tab
3. Search for a model (e.g., "llama-3")
4. Click **Download**
5. Go to **Chat** tab
6. Select your model and start chatting

### Local Server Mode

```bash
# Start server from LM Studio
# Click "Local Server" tab
# Toggle "Start Server"
# Server runs on http://localhost:1234
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:1234/v1", api_key="not-needed")
response = client.chat.completions.create(
    model="local-model",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 10GB | 100GB+ |
| GPU VRAM | 4GB | 8GB+ |
| OS | macOS 13+, Windows 10+, Linux | Latest versions |

### Pricing

**Free for Personal Use**

### Pros & Cons

**Pros:**
- Beautiful, intuitive interface
- Excellent model discovery and management
- Built-in chat with history
- Great for beginners
- Regular updates and improvements

**Cons:**
- Closed source
- Less scriptable than CLI tools
- Model library smaller than Ollama's
- Higher memory footprint

---

## text-generation-webui

**The most flexible local LLM interface with extensive extensions**

[GitHub](https://github.com/oobabooga/text-generation-webui) | [Wiki](https://github.com/oobabooga/text-generation-webui/wiki)

### Overview

text-generation-webui (also known as "oobabooga") is a Gradio-based web UI that supports multiple backends and offers extensive customization through extensions.

### Features

- **Multiple Backends**: Transformers, llama.cpp, ExLlama, AutoGPTQ
- **Extensions System**: API, gallery, live character, multimodal
- **Advanced Controls**: Temperature, top-p, repetition penalty
- **Character System**: Create and share AI characters
- **Training**: LoRA fine-tuning support
- **Multi-modal**: Image understanding with LLaVA

### Installation

```bash
# Clone repository
git clone https://github.com/oobabooga/text-generation-webui
cd text-generation-webui

# Run installer (creates conda environment)
# Linux/macOS
./start_linux.sh

# Windows
start_windows.bat
```

### Quick Start

```bash
# Start with default settings
python server.py

# Start with API enabled
python server.py --api

# Start with specific model
python server.py --model llama-2-7b-chat
```

### Extension Examples

```bash
# Install extension
cd extensions
git clone https://github.com/extension-author/extension-name

# Enable in UI
# Settings -> Extensions -> Enable
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 16GB | 32GB+ |
| Storage | 20GB | 100GB+ |
| GPU VRAM | 8GB | 12GB+ |
| Python | 3.10+ | 3.11 |

### Pricing

**Free and Open Source** (AGPL-3.0)

### Pros & Cons

**Pros:**
- Most flexible and customizable
- Extensive extension ecosystem
- Multiple backend support
- Advanced generation controls
- Active community

**Cons:**
- Steeper learning curve
- More complex installation
- Can be resource-intensive
- Updates may break configurations

---

## GPT4All

**Free, local, privacy-aware chatbot for everyone**

[Website](https://gpt4all.io) | [GitHub](https://github.com/nomic-ai/gpt4all) | [Documentation](https://docs.gpt4all.io)

### Overview

GPT4All focuses on making local AI accessible to everyone with a simple desktop application and straightforward experience.

### Features

- **Simple Desktop App**: One-click install and run
- **LocalDocs**: Chat with your documents locally
- **Model Repository**: Curated, tested models
- **Cross-Platform**: Windows, macOS, Linux, Ubuntu
- **Plugins**: Extensible functionality
- **No Technical Knowledge Required**: Designed for beginners

### Installation

```bash
# Download installer from gpt4all.io
# Or use pip for Python bindings
pip install gpt4all
```

### Quick Start (Python)

```python
from gpt4all import GPT4All

model = GPT4All("mistral-7b-instruct-v0.1.Q4_0.gguf")
output = model.generate("Explain machine learning", max_tokens=200)
print(output)
```

### LocalDocs Feature

1. Click **LocalDocs** in sidebar
2. Add folder with documents
3. Enable for chat
4. Ask questions about your documents

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| CPU | AVX support | AVX2 |
| GPU | Optional | NVIDIA/AMD |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Extremely beginner-friendly
- Simple, clean interface
- Good documentation Q&A feature
- Python bindings available
- Curated model selection

**Cons:**
- Fewer models than alternatives
- Limited advanced features
- Less customization options
- GPU support is partial

---

## LocalAI

**The free, Open Source OpenAI alternative**

[Website](https://localai.io) | [GitHub](https://github.com/mudler/LocalAI) | [Documentation](https://localai.io/docs/)

### Overview

LocalAI provides a drop-in replacement for OpenAI's API that runs entirely locally. It's perfect for projects that need API compatibility without cloud dependencies.

### Features

- **OpenAI API Compatible**: Direct replacement for OpenAI calls
- **Multiple Model Types**: LLM, embeddings, audio transcription, images
- **Docker Ready**: Easy containerized deployment
- **Model Gallery**: Download models from built-in gallery
- **P2P Inference**: Distribute inference across machines
- **No GPU Required**: Runs on CPU (GPU optional)

### Installation

```bash
# Docker (recommended)
docker run -p 8080:8080 --name localai -ti localai/localai:latest-aio-cpu

# With GPU
docker run --gpus all -p 8080:8080 localai/localai:latest-aio-gpu-nvidia-cuda-12

# Binary installation
curl https://localai.io/install.sh | sh
```

### Quick Start

```bash
# Start LocalAI
localai run

# Install a model
localai models install llama-3.2-1b-instruct

# Or use Docker
docker run -p 8080:8080 localai/localai:latest-aio-cpu
```

### API Usage

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8080/v1", api_key="not-needed")

# Chat completion
response = client.chat.completions.create(
    model="llama-3.2-1b-instruct",
    messages=[{"role": "user", "content": "Hello!"}]
)

# Embeddings
embeddings = client.embeddings.create(
    model="text-embedding-ada-002",
    input="Your text here"
)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 10GB | 100GB+ |
| GPU VRAM | Optional | 8GB+ |
| Docker | Recommended | Required for easy setup |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Perfect OpenAI API compatibility
- Supports many model types (text, image, audio)
- Excellent for existing OpenAI codebases
- Active development
- Good Docker support

**Cons:**
- More complex setup than Ollama
- Documentation can be sparse
- Some features still in development
- Resource-intensive for full features

---

## Jan

**Turn your computer into an AI computer**

[Website](https://jan.ai) | [GitHub](https://github.com/janhq/jan) | [Documentation](https://jan.ai/docs/)

### Overview

Jan is a ChatGPT alternative that runs 100% offline on your computer. It provides a polished desktop experience focused on privacy and ease of use.

### Features

- **100% Offline**: No data leaves your computer
- **ChatGPT-like UI**: Familiar conversation interface
- **Model Hub**: Browse and download models
- **Extensions**: Extensible through plugins
- **Local Server**: OpenAI-compatible API
- **Conversation History**: Stored locally

### Installation

Download from [jan.ai](https://jan.ai) for your platform:
- Windows
- macOS (Intel & Apple Silicon)
- Linux (AppImage, deb)

### Quick Start

1. Download and install Jan
2. Launch the application
3. Go to **Hub** tab
4. Download a model (e.g., Llama 3.2)
5. Start chatting in **Chat** tab

### API Server

```bash
# Enable in Settings -> Local API Server
# Default: http://localhost:1337
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:1337/v1", api_key="sk-xxxxxx")
response = client.chat.completions.create(
    model="llama-3.2-1b-instruct",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 10GB | 100GB+ |
| GPU VRAM | Optional | 8GB+ |
| OS | macOS 13+, Windows 10+, Linux | Latest |

### Pricing

**Free and Open Source** (AGPL-3.0)

### Pros & Cons

**Pros:**
- Beautiful, intuitive interface
- True ChatGPT alternative experience
- Strong privacy focus
- Good model hub
- Active development

**Cons:**
- Newer than some alternatives
- Smaller model selection
- Extension ecosystem still growing
- Some features in development

---

## Haplo AI

**Private AI assistant for iOS and macOS**

[Website](https://haplo.ai) | [App Store](https://apps.apple.com/app/haplo-ai)

### Overview

Haplo AI brings local LLM capabilities to Apple devices with a native app experience.

### Features

- **Native Apple App**: Optimized for iOS and macOS
- **On-Device Processing**: Models run locally
- **Apple Silicon Optimized**: Full Metal GPU support
- **Private**: No data collection
- **Siri Integration**: Use with voice commands

### Installation

Download from the Mac App Store or iOS App Store.

### System Requirements

| Component | Requirement |
|-----------|-------------|
| macOS | 13.0+ |
| iOS | 16.0+ |
| RAM | 8GB+ |
| Chip | Apple Silicon (M1+) |

### Pricing

**Freemium** - Free with premium features

### Pros & Cons

**Pros:**
- Native Apple experience
- Apple Silicon optimization
- Clean, simple interface
- Good for mobile use

**Cons:**
- Apple ecosystem only
- Limited model selection
- Premium features require payment
- Less customizable

---

## Msty

**Clean, cross-platform local AI assistant**

[Website](https://msty.app) | [GitHub](https://github.com/msty-app/msty)

### Overview

Msty provides a clean, modern interface for running local LLMs across all major platforms.

### Features

- **Cross-Platform**: Windows, macOS, Linux
- **Modern UI**: Clean, minimalist design
- **Multiple Models**: Support for various model formats
- **Conversation Management**: Organize and export chats
- **Local Storage**: All data stays on device

### Installation

Download from [msty.app](https://msty.app)

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| GPU | Optional | Recommended |

### Pricing

**Free** with optional premium features

### Pros & Cons

**Pros:**
- Clean, modern interface
- Good cross-platform support
- Simple to use
- Active development

**Cons:**
- Smaller feature set
- Less model support than major tools
- Newer, less established

---

## Comparison Table

| Feature | Ollama | LM Studio | text-gen-webui | GPT4All | LocalAI | Jan |
|---------|--------|-----------|----------------|---------|---------|-----|
| **Ease of Setup** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **GUI** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ |
| **Model Library** | 100+ | 50+ | Any | Curated | Gallery | Hub |
| **API Server** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **OpenAI Compatible** | ✅ | ✅ | ✅ | Partial | ✅ | ✅ |
| **Extensions** | Limited | ❌ | ✅ | ✅ | ✅ | ✅ |
| **GPU Support** | Full | Full | Full | Partial | Full | Full |
| **License** | MIT | Proprietary | AGPL | MIT | MIT | AGPL |
| **Best For** | Developers | Beginners | Power Users | Everyone | API Users | Desktop |

---

## Choosing the Right Runtime

### For Beginners
**GPT4All** or **Jan** - Simple installation, minimal configuration, good defaults.

### For Developers
**Ollama** - CLI-friendly, scriptable, excellent documentation, API compatibility.

### For Power Users
**text-generation-webui** - Maximum customization, extensions, multiple backends.

### For API Migration
**LocalAI** - Drop-in replacement for OpenAI API, supports multiple model types.

### For Desktop Experience
**LM Studio** or **Jan** - Beautiful GUI, model management, conversation history.

### For Apple Users
**Ollama** (CLI) or **LM Studio** (GUI) - Best Apple Silicon optimization.

---

[Back to Main README](../README.md)
