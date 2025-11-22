# Orchestration Tools for Local AI

> Workflow automation and pipeline management for local AI systems.

## Table of Contents

- [Overview](#overview)
- [n8n](#n8n)
- [Apache Airflow](#apache-airflow)
- [Prefect](#prefect)
- [Dagster](#dagster)
- [Docker Compose Templates](#docker-compose-templates)
- [Custom Orchestration](#custom-orchestration)

---

## Overview

Orchestration tools help you:

- Automate AI workflows
- Schedule recurring tasks
- Chain multiple AI operations
- Handle errors and retries
- Monitor pipeline health
- Scale processing

---

## n8n

**Self-hosted workflow automation**

[Website](https://n8n.io) | [GitHub](https://github.com/n8n-io/n8n) | [Documentation](https://docs.n8n.io)

### Overview

n8n is a fair-code workflow automation tool that can be self-hosted and extended with custom nodes.

### Features

- **Visual Workflow Builder**: Drag-and-drop interface
- **200+ Integrations**: Pre-built nodes
- **Self-hosted**: Complete data control
- **Custom Nodes**: Build your own integrations
- **Webhooks**: Trigger workflows externally
- **JavaScript Support**: Custom code in workflows

### Installation

```bash
# Docker
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n

# npm
npm install n8n -g
n8n start
```

### Ollama Integration

```javascript
// Custom function node
const response = await fetch('http://localhost:11434/api/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'llama3.2',
    prompt: $input.item.json.text,
    stream: false
  })
});

const result = await response.json();
return { json: { response: result.response } };
```

### Example Workflow: Document Processing

```
Webhook → Extract Text → Chunk → Embed → Store in ChromaDB → Notify
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 2GB | 4GB+ |
| Storage | 1GB | 10GB+ |
| Node.js | 18+ | 20+ |

### Pricing

**Fair-code License** (free for most uses)

---

## Apache Airflow

**Platform for workflow orchestration**

[Website](https://airflow.apache.org) | [GitHub](https://github.com/apache/airflow) | [Documentation](https://airflow.apache.org/docs)

### Overview

Apache Airflow is a mature platform for programmatically authoring, scheduling, and monitoring workflows.

### Features

- **DAG-based Workflows**: Directed acyclic graphs
- **Scheduling**: Cron-like scheduling
- **Monitoring**: Web UI for tracking
- **Extensible**: Custom operators and hooks
- **Scaling**: Distributed execution
- **Backfill**: Run historical jobs

### Installation

```bash
# Docker (recommended)
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml'
docker-compose up -d

# pip
pip install apache-airflow
airflow standalone
```

### Local AI DAG Example

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime
import requests

def generate_text(**context):
    prompt = context['ti'].xcom_pull(task_ids='get_prompt')
    response = requests.post(
        'http://localhost:11434/api/generate',
        json={'model': 'llama3.2', 'prompt': prompt, 'stream': False}
    )
    return response.json()['response']

def embed_text(**context):
    text = context['ti'].xcom_pull(task_ids='generate')
    response = requests.post(
        'http://localhost:11434/api/embeddings',
        json={'model': 'nomic-embed-text', 'prompt': text}
    )
    return response.json()['embedding']

with DAG(
    'local_ai_pipeline',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@daily'
) as dag:

    get_prompt = PythonOperator(
        task_id='get_prompt',
        python_callable=lambda: "Summarize today's news"
    )

    generate = PythonOperator(
        task_id='generate',
        python_callable=generate_text
    )

    embed = PythonOperator(
        task_id='embed',
        python_callable=embed_text
    )

    get_prompt >> generate >> embed
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 5GB | 20GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (Apache 2.0)

---

## Prefect

**Modern workflow orchestration**

[Website](https://www.prefect.io) | [GitHub](https://github.com/PrefectHQ/prefect) | [Documentation](https://docs.prefect.io)

### Overview

Prefect provides a modern, Pythonic approach to workflow orchestration with easy-to-use decorators.

### Features

- **Python-native**: Simple decorators
- **Self-hosted Server**: Complete local control
- **Caching**: Task result caching
- **Retries**: Automatic retry logic
- **Scheduling**: Built-in scheduler
- **Observability**: Flow run tracking

### Installation

```bash
pip install prefect

# Start local server
prefect server start
```

### Local AI Flow Example

```python
from prefect import flow, task
import requests

@task(retries=3, retry_delay_seconds=60)
def call_ollama(prompt: str) -> str:
    response = requests.post(
        'http://localhost:11434/api/generate',
        json={'model': 'llama3.2', 'prompt': prompt, 'stream': False}
    )
    return response.json()['response']

@task
def store_embedding(text: str, collection: str):
    # Store in ChromaDB
    import chromadb
    client = chromadb.PersistentClient(path='./chroma')
    coll = client.get_or_create_collection(collection)
    coll.add(documents=[text], ids=[f"doc_{len(coll.get()['ids'])}"])
    return True

@flow(name="AI Document Processing")
def process_documents(documents: list[str]):
    results = []
    for doc in documents:
        summary = call_ollama(f"Summarize: {doc}")
        store_embedding(summary, "summaries")
        results.append(summary)
    return results

# Run
process_documents(["Document 1 content", "Document 2 content"])
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 2GB | 4GB+ |
| Storage | 2GB | 10GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (Apache 2.0)

Cloud option available

---

## Dagster

**Data orchestration platform**

[Website](https://dagster.io) | [GitHub](https://github.com/dagster-io/dagster) | [Documentation](https://docs.dagster.io)

### Overview

Dagster is a data orchestration platform with strong typing and asset-based thinking.

### Features

- **Assets**: Model data assets explicitly
- **Type System**: Strong typing for data
- **Testing**: Built-in testing support
- **Observability**: Rich metadata tracking
- **Partitioning**: Handle time-partitioned data
- **Resources**: Dependency injection

### Installation

```bash
pip install dagster dagster-webserver

# Start UI
dagster dev
```

### Local AI Pipeline

```python
from dagster import asset, Definitions
import requests
import chromadb

@asset
def raw_documents() -> list[str]:
    """Load raw documents."""
    return ["Document 1", "Document 2", "Document 3"]

@asset
def summaries(raw_documents: list[str]) -> list[str]:
    """Generate summaries using local LLM."""
    results = []
    for doc in raw_documents:
        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': 'llama3.2', 'prompt': f"Summarize: {doc}", 'stream': False}
        )
        results.append(response.json()['response'])
    return results

@asset
def indexed_summaries(summaries: list[str]) -> int:
    """Store summaries in vector database."""
    client = chromadb.PersistentClient(path='./chroma')
    collection = client.get_or_create_collection('summaries')

    collection.add(
        documents=summaries,
        ids=[f"summary_{i}" for i in range(len(summaries))]
    )

    return len(summaries)

defs = Definitions(assets=[raw_documents, summaries, indexed_summaries])
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 2GB | 4GB+ |
| Storage | 2GB | 10GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (Apache 2.0)

---

## Docker Compose Templates

### Complete Local AI Stack

```yaml
# docker-compose.yml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    volumes:
      - open_webui_data:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama

  chromadb:
    image: chromadb/chroma
    container_name: chromadb
    ports:
      - "8000:8000"
    volumes:
      - chroma_data:/chroma/chroma

  anythingllm:
    image: mintplexlabs/anythingllm
    container_name: anythingllm
    ports:
      - "3001:3001"
    volumes:
      - anythingllm_data:/app/server/storage
    environment:
      - LLM_PROVIDER=ollama
      - OLLAMA_BASE_PATH=http://ollama:11434
      - VECTOR_DB=chroma
      - CHROMA_ENDPOINT=http://chromadb:8000

  n8n:
    image: n8nio/n8n
    container_name: n8n
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=password

volumes:
  ollama_data:
  open_webui_data:
  chroma_data:
  anythingllm_data:
  n8n_data:
```

### RAG Pipeline Stack

```yaml
# rag-stack.yml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama:/root/.ollama

  milvus:
    image: milvusdb/milvus:latest
    ports:
      - "19530:19530"
    environment:
      - ETCD_ENDPOINTS=etcd:2379
      - MINIO_ADDRESS=minio:9000
    depends_on:
      - etcd
      - minio

  etcd:
    image: quay.io/coreos/etcd:v3.5.5
    environment:
      - ETCD_AUTO_COMPACTION_MODE=revision
      - ETCD_AUTO_COMPACTION_RETENTION=1000

  minio:
    image: minio/minio
    ports:
      - "9000:9000"
    environment:
      - MINIO_ACCESS_KEY=minioadmin
      - MINIO_SECRET_KEY=minioadmin
    command: minio server /data

  rag-api:
    build: ./rag-api
    ports:
      - "8080:8080"
    environment:
      - OLLAMA_URL=http://ollama:11434
      - MILVUS_HOST=milvus
      - MILVUS_PORT=19530
    depends_on:
      - ollama
      - milvus

volumes:
  ollama:
```

---

## Custom Orchestration

### Simple Python Orchestrator

```python
import asyncio
from dataclasses import dataclass
from typing import Callable, Any
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@dataclass
class Task:
    name: str
    func: Callable
    depends_on: list[str] = None

class LocalAIOrchestrator:
    def __init__(self):
        self.tasks: dict[str, Task] = {}
        self.results: dict[str, Any] = {}

    def register(self, name: str, depends_on: list[str] = None):
        def decorator(func):
            self.tasks[name] = Task(name, func, depends_on or [])
            return func
        return decorator

    async def run(self, task_name: str):
        task = self.tasks[task_name]

        # Run dependencies first
        for dep in task.depends_on:
            if dep not in self.results:
                await self.run(dep)

        # Get dependency results
        dep_results = {dep: self.results[dep] for dep in task.depends_on}

        # Execute task
        logger.info(f"Running task: {task_name}")
        if asyncio.iscoroutinefunction(task.func):
            result = await task.func(**dep_results)
        else:
            result = task.func(**dep_results)

        self.results[task_name] = result
        return result

    async def run_all(self):
        """Run all tasks respecting dependencies."""
        for task_name in self.tasks:
            if task_name not in self.results:
                await self.run(task_name)
        return self.results

# Usage
orchestrator = LocalAIOrchestrator()

@orchestrator.register("load_documents")
def load_documents():
    return ["Doc 1", "Doc 2", "Doc 3"]

@orchestrator.register("generate_summaries", depends_on=["load_documents"])
async def generate_summaries(load_documents):
    import aiohttp
    async with aiohttp.ClientSession() as session:
        summaries = []
        for doc in load_documents:
            async with session.post(
                'http://localhost:11434/api/generate',
                json={'model': 'llama3.2', 'prompt': f"Summarize: {doc}", 'stream': False}
            ) as resp:
                result = await resp.json()
                summaries.append(result['response'])
        return summaries

@orchestrator.register("store_embeddings", depends_on=["generate_summaries"])
def store_embeddings(generate_summaries):
    import chromadb
    client = chromadb.PersistentClient(path='./chroma')
    collection = client.get_or_create_collection('summaries')
    collection.add(
        documents=generate_summaries,
        ids=[f"summary_{i}" for i in range(len(generate_summaries))]
    )
    return len(generate_summaries)

# Run pipeline
asyncio.run(orchestrator.run_all())
```

---

## Comparison Table

| Tool | Ease of Use | Visual UI | Self-hosted | Best For |
|------|-------------|-----------|-------------|----------|
| n8n | ⭐⭐⭐⭐⭐ | ✅ | ✅ | Visual workflows |
| Airflow | ⭐⭐⭐ | ✅ | ✅ | Complex scheduling |
| Prefect | ⭐⭐⭐⭐ | ✅ | ✅ | Python workflows |
| Dagster | ⭐⭐⭐ | ✅ | ✅ | Data pipelines |
| Custom | ⭐⭐ | ❌ | ✅ | Simple needs |

---

[Back to Main README](../README.md)
