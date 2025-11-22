# Knowledge Storage for Local AI

> Persistent memory and knowledge base solutions for AI applications.

## Table of Contents

- [Overview](#overview)
- [Memary](#memary)
- [Letta](#letta)
- [LocalRecall](#localrecall)
- [Obsidian + Plugins](#obsidian--plugins)
- [Supermemory](#supermemory)
- [Khoj](#khoj)
- [Comparison Table](#comparison-table)

---

## Overview

Knowledge storage systems help AI assistants maintain context, remember user preferences, and build upon past interactions. Key capabilities:

- **Persistent Memory**: Remember across sessions
- **Semantic Retrieval**: Find relevant past information
- **Knowledge Graphs**: Connect related concepts
- **User Personalization**: Learn preferences over time

---

## Memary

**Memory management for AI agents**

[GitHub](https://github.com/kingjulio8238/memary) | [Documentation](https://github.com/kingjulio8238/memary/blob/main/README.md)

### Overview

Memary provides sophisticated memory management for AI agents, enabling them to build and maintain knowledge over time.

### Features

- **Long-term Memory**: Persist information across sessions
- **Knowledge Graphs**: Entity relationship storage
- **Memory Types**: Episodic, semantic, procedural
- **Retrieval**: Context-aware memory recall
- **Local Storage**: All data stored locally
- **Agent Integration**: Works with LangChain, LlamaIndex

### Installation

```bash
pip install memary
```

### Quick Start

```python
from memary import MemaryClient

# Initialize
client = MemaryClient(
    storage_path="./memory_db",
    embedding_model="local"  # Use local embeddings
)

# Store memory
client.store_memory(
    content="User prefers Python over JavaScript",
    memory_type="preference",
    metadata={"user_id": "user1"}
)

# Retrieve relevant memories
memories = client.recall(
    query="What programming languages does the user like?",
    user_id="user1",
    top_k=5
)

# Build knowledge graph
client.add_entity("Python", entity_type="language")
client.add_entity("User", entity_type="person")
client.add_relationship("User", "prefers", "Python")
```

### Integration with Agents

```python
from langchain.agents import AgentExecutor
from memary import MemaryRetriever

# Create retriever
retriever = MemaryRetriever(client)

# Use in agent
agent = AgentExecutor(
    tools=[...],
    memory=retriever
)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 1GB | 10GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Good memory management
- Knowledge graph support
- Multiple memory types
- Local storage

**Cons:**
- Newer project
- Limited documentation
- Smaller community
- Still evolving

---

## Letta

**Persistent memory system for LLM applications**

[Website](https://letta.com) | [GitHub](https://github.com/letta-ai/letta) | [Documentation](https://docs.letta.com)

### Overview

Letta (formerly MemGPT) provides stateful agents with persistent memory, enabling long-term conversations and knowledge accumulation.

### Features

- **Persistent Memory**: Unlimited context through memory management
- **Self-editing Memory**: Agents manage their own memory
- **Vector Database Integration**: ChromaDB, Milvus, etc.
- **Local LLMs**: Ollama, LM Studio support
- **Multi-user**: Support multiple agents and users
- **REST API**: Easy integration

### Installation

```bash
pip install letta
```

### Quick Start

```bash
# Configure for local
letta configure

# Start server
letta server

# Use CLI
letta run
```

### Configuration for Local

```bash
# Set local LLM
letta configure --model ollama/llama3.2

# Or with environment
export LETTA_LLM_ENDPOINT="http://localhost:11434"
export LETTA_LLM_MODEL="llama3.2"
```

### Python Usage

```python
from letta import create_client

# Create client
client = create_client()

# Create agent
agent = client.create_agent(
    name="memory_agent",
    llm_config={
        "model": "ollama/llama3.2",
        "model_endpoint": "http://localhost:11434"
    }
)

# Send message
response = client.send_message(
    agent_id=agent.id,
    message="Remember that my favorite color is blue"
)

# Later...
response = client.send_message(
    agent_id=agent.id,
    message="What's my favorite color?"
)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Python | 3.10+ | 3.11 |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Excellent memory management
- Self-editing memory
- Good local model support
- Active development

**Cons:**
- Complex architecture
- Resource intensive
- Learning curve
- Memory overhead

---

## LocalRecall

**Local semantic search and retrieval**

[GitHub](https://github.com/localrecall/localrecall)

### Overview

LocalRecall focuses on semantic search for personal knowledge management, making it easy to find and retrieve information.

### Features

- **Semantic Search**: Find by meaning
- **Multiple Formats**: PDF, TXT, MD, etc.
- **Local Embeddings**: Privacy-preserving
- **Fast Indexing**: Quick document processing
- **CLI & API**: Multiple interfaces
- **Simple Setup**: Minimal configuration

### Installation

```bash
pip install localrecall
```

### Quick Start

```bash
# Index documents
localrecall index ./my-documents

# Search
localrecall search "machine learning concepts"

# Interactive mode
localrecall interactive
```

### Python API

```python
from localrecall import LocalRecall

# Initialize
lr = LocalRecall("./knowledge_base")

# Index documents
lr.index("./documents")

# Search
results = lr.search(
    query="what is neural network",
    top_k=5
)

for result in results:
    print(f"Score: {result.score}")
    print(f"Content: {result.content}\n")
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 2GB | 20GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Simple and focused
- Good for personal use
- Fast retrieval
- Easy setup

**Cons:**
- Limited features
- No memory management
- Basic interface
- Small community

---

## Obsidian + Plugins

**Note-taking with AI-powered knowledge management**

[Website](https://obsidian.md) | [Community Plugins](https://obsidian.md/plugins)

### Overview

Obsidian is a powerful note-taking app that can be enhanced with AI plugins for local knowledge management.

### Key Plugins for Local AI

#### Smart Connections
- Semantic search across notes
- Local embedding generation
- Find related notes automatically

```
Settings → Community Plugins → Browse → "Smart Connections"
```

#### Copilot
- Chat with your notes
- Local LLM support (Ollama)
- Context-aware responses

```
Settings → Community Plugins → Browse → "Copilot"
```

#### Local GPT
- Use local models in Obsidian
- Ollama integration
- Custom prompts

### Configuration for Local AI

```yaml
# Smart Connections settings
embedding_model: local
local_embedding_model: BAAI/bge-small-en-v1.5

# Copilot settings
llm_provider: ollama
ollama_model: llama3.2
ollama_base_url: http://localhost:11434
```

### Workflow

1. Take notes in Obsidian
2. Plugins generate embeddings
3. Search semantically across notes
4. Chat with AI about your knowledge
5. Discover connections automatically

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 1GB | 10GB+ |
| Obsidian | 1.0+ | Latest |

### Pricing

**Obsidian**: Free for personal use
**Plugins**: Free and open source

### Pros & Cons

**Pros:**
- Great note-taking experience
- Rich plugin ecosystem
- Local-first philosophy
- Markdown based
- Cross-platform

**Cons:**
- Requires multiple plugins
- Plugin quality varies
- Setup can be complex
- Not designed for AI primarily

---

## Supermemory

**Bookmark and knowledge organization with AI**

[Website](https://supermemory.com) | [GitHub](https://github.com/supermemory/supermemory)

### Overview

Supermemory helps organize bookmarks, notes, and knowledge with AI-powered semantic search and organization.

### Features

- **Bookmark Management**: Save and organize links
- **Semantic Search**: Find by meaning
- **Auto-tagging**: AI-generated tags
- **Browser Extension**: Quick capture
- **Local Option**: Self-host available
- **Canvas View**: Visual organization

### Self-Hosting

```bash
# Clone repository
git clone https://github.com/supermemory/supermemory
cd supermemory

# Setup
docker-compose up -d

# Configure local LLM (in .env)
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://localhost:11434
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 5GB | 50GB+ |
| Docker | Required | Required |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Good for bookmarks
- Nice UI
- Self-hostable
- Browser extension

**Cons:**
- Primarily cloud-focused
- Self-host more complex
- Limited local LLM support
- Newer project

---

## Khoj

**Personal AI assistant for your knowledge**

[Website](https://khoj.dev) | [GitHub](https://github.com/khoj-ai/khoj) | [Documentation](https://docs.khoj.dev)

### Overview

Khoj is a personal AI assistant that can search and chat with your notes, documents, and images locally.

### Features

- **Multi-format Support**: Org, Markdown, PDF, images
- **Semantic Search**: Fast retrieval
- **Chat Interface**: Conversational AI
- **Local LLMs**: Ollama, LM Studio support
- **Multiple Interfaces**: Web, Emacs, Obsidian
- **Self-hosted**: Complete privacy

### Installation

```bash
# Using pip
pip install khoj-assistant

# Using Docker
docker run -p 42110:42110 ghcr.io/khoj-ai/khoj:latest
```

### Configuration for Local

```bash
# Start with Ollama
khoj --chat-model ollama/llama3.2

# Or configure in settings
# Web UI → Settings → Chat → Model
```

### Setup

1. Start Khoj server
2. Open web UI at localhost:42110
3. Configure content sources
4. Set up local LLM
5. Start searching/chatting

### Obsidian Integration

```
Settings → Community Plugins → Browse → "Khoj"
Configure Khoj URL: http://localhost:42110
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Python | 3.10+ | 3.11 |

### Pricing

**Free and Open Source** (GPL-3.0)

Cloud option available

### Pros & Cons

**Pros:**
- Good local LLM support
- Multiple interfaces
- Image understanding
- Obsidian integration
- Active development

**Cons:**
- Setup complexity
- Resource intensive
- Learning curve
- Fewer features than cloud

---

## Comparison Table

| Feature | Memary | Letta | LocalRecall | Obsidian | Supermemory | Khoj |
|---------|--------|-------|-------------|----------|-------------|------|
| **Ease of Setup** | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Memory Management** | ✅ | ✅✅ | ❌ | ❌ | ❌ | ❌ |
| **Semantic Search** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Knowledge Graph** | ✅ | ❌ | ❌ | Plugin | ❌ | ❌ |
| **Local LLM** | ✅ | ✅ | ❌ | Plugin | ⚠️ | ✅ |
| **UI Included** | ❌ | ✅ | CLI | ✅ | ✅ | ✅ |
| **Best For** | Agents | Long-term memory | Simple search | Note-taking | Bookmarks | Personal AI |

---

## Building a Local Knowledge System

Here's a recommended stack for personal knowledge management:

### Simple Setup

```
Obsidian + Smart Connections + Copilot
├── Notes in Markdown
├── Local embeddings
├── Chat with Ollama
└── Automatic connections
```

### Developer Setup

```
Letta + ChromaDB + Ollama
├── Persistent agent memory
├── Vector storage
├── Local LLM inference
└── Python API access
```

### Example: Personal Knowledge Agent

```python
from letta import create_client
import chromadb

# Setup Letta with local LLM
client = create_client()

agent = client.create_agent(
    name="knowledge_keeper",
    llm_config={
        "model": "ollama/llama3.2",
        "model_endpoint": "http://localhost:11434"
    },
    system="You are a personal knowledge assistant.
            Remember important information the user shares
            and help them recall it when needed."
)

# Use the agent
response = client.send_message(
    agent_id=agent.id,
    message="Remember: The project deadline is March 15th"
)

# Later...
response = client.send_message(
    agent_id=agent.id,
    message="When is the project deadline?"
)
# Agent recalls: "The project deadline is March 15th"
```

---

[Back to Main README](../README.md)
