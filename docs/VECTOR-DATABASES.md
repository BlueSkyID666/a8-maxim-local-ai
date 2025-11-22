# Vector Databases for Local AI

> Store and query embeddings locally for semantic search and RAG applications.

## Table of Contents

- [Overview](#overview)
- [ChromaDB](#chromadb)
- [Milvus](#milvus)
- [Weaviate](#weaviate)
- [Postgres + pgvector](#postgres--pgvector)
- [Redis](#redis)
- [LocalRecall](#localrecall)
- [Comparison Table](#comparison-table)
- [Choosing a Vector Database](#choosing-a-vector-database)

---

## Overview

Vector databases store numerical representations (embeddings) of text, images, or other data, enabling semantic similarity search. They're essential for:

- **RAG Systems**: Retrieve relevant context for LLM prompts
- **Semantic Search**: Find similar content based on meaning
- **Recommendation Systems**: Suggest related items
- **Deduplication**: Find near-duplicate content

---

## ChromaDB

**The AI-native open-source embedding database**

[Website](https://www.trychroma.com) | [GitHub](https://github.com/chroma-core/chroma) | [Documentation](https://docs.trychroma.com)

### Overview

ChromaDB is designed specifically for AI applications with a focus on simplicity. It's the perfect choice for getting started with vector search.

### Features

- **Simple API**: Intuitive Python and JavaScript APIs
- **Built-in Embedding**: Optional automatic embedding generation
- **Persistent Storage**: Save collections to disk
- **Filtering**: Metadata filtering on queries
- **Self-hosting**: Run locally or in Docker
- **Multi-modal**: Support for text and images

### Installation

```bash
pip install chromadb
```

### Quick Start

```python
import chromadb
from chromadb.utils import embedding_functions

# Create client (persistent storage)
client = chromadb.PersistentClient(path="./chroma_db")

# Create embedding function (uses sentence-transformers by default)
ef = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="all-MiniLM-L6-v2"
)

# Create collection
collection = client.create_collection(
    name="documents",
    embedding_function=ef
)

# Add documents
collection.add(
    documents=["Document 1 content", "Document 2 content"],
    metadatas=[{"source": "file1"}, {"source": "file2"}],
    ids=["doc1", "doc2"]
)

# Query
results = collection.query(
    query_texts=["search query"],
    n_results=5
)

print(results['documents'])
```

### Docker Setup

```bash
docker pull chromadb/chroma
docker run -p 8000:8000 chromadb/chroma
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 2GB | 8GB+ |
| Storage | 1GB | 50GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Easiest to get started
- Great documentation
- Built-in embedding functions
- Active development
- Good Python integration

**Cons:**
- Not designed for massive scale
- Limited distributed support
- Fewer index types
- Newer than some alternatives

---

## Milvus

**The world's most advanced vector database**

[Website](https://milvus.io) | [GitHub](https://github.com/milvus-io/milvus) | [Documentation](https://milvus.io/docs)

### Overview

Milvus is a highly scalable vector database with excellent indexing speed and production-ready features. It's ideal for larger deployments.

### Features

- **High Performance**: Optimized for billion-scale vectors
- **Multiple Index Types**: FLAT, IVF, HNSW, DiskANN
- **Hybrid Search**: Vector + scalar filtering
- **Distributed**: Scale horizontally
- **GPU Acceleration**: Optional GPU indexing
- **Time Travel**: Query historical data states

### Installation

```bash
# Milvus Lite (embedded, perfect for local)
pip install pymilvus

# Milvus Standalone (Docker)
wget https://github.com/milvus-io/milvus/releases/download/v2.3.3/milvus-standalone-docker-compose.yml -O docker-compose.yml
docker-compose up -d
```

### Quick Start

```python
from pymilvus import MilvusClient

# Connect (Milvus Lite - embedded)
client = MilvusClient("milvus_demo.db")

# Create collection
client.create_collection(
    collection_name="demo",
    dimension=128
)

# Insert vectors
import random
vectors = [[random.random() for _ in range(128)] for _ in range(100)]
data = [{"id": i, "vector": vectors[i]} for i in range(100)]

client.insert(collection_name="demo", data=data)

# Search
results = client.search(
    collection_name="demo",
    data=[vectors[0]],
    limit=3
)

print(results)
```

### System Requirements

| Component | Minimum (Lite) | Production |
|-----------|----------------|------------|
| RAM | 2GB | 16GB+ |
| Storage | 1GB | 100GB+ |
| CPU | 2 cores | 8+ cores |

### Pricing

**Free and Open Source** (Apache 2.0)

Managed service: [Zilliz Cloud](https://zilliz.com)

### Pros & Cons

**Pros:**
- Excellent performance at scale
- Many index options
- Production-ready
- GPU acceleration available
- Active community

**Cons:**
- More complex setup
- Higher resource usage
- Steeper learning curve
- Overkill for small projects

---

## Weaviate

**AI-native vector database with integrated ML**

[Website](https://weaviate.io) | [GitHub](https://github.com/weaviate/weaviate) | [Documentation](https://weaviate.io/developers/weaviate)

### Overview

Weaviate combines vector search with ML pipelines, allowing you to build AI applications with built-in vectorization.

### Features

- **Integrated Vectorization**: Built-in ML model support
- **GraphQL API**: Flexible query interface
- **Hybrid Search**: Vector + keyword search
- **Modules**: Extensible with modules
- **Multi-tenancy**: Isolated data for multiple users
- **Generative Search**: Built-in RAG capabilities

### Installation

```bash
# Docker
docker run -p 8080:8080 -p 50051:50051 cr.weaviate.io/semitechnologies/weaviate:latest

# Docker Compose (recommended)
curl -o docker-compose.yml https://raw.githubusercontent.com/weaviate/weaviate/master/docker-compose.yml
docker-compose up -d
```

### Quick Start

```python
import weaviate
from weaviate.classes.config import Configure, Property, DataType

# Connect
client = weaviate.connect_to_local()

# Create collection with vectorizer
collection = client.collections.create(
    name="Document",
    vectorizer_config=Configure.Vectorizer.text2vec_transformers(),
    properties=[
        Property(name="content", data_type=DataType.TEXT),
        Property(name="source", data_type=DataType.TEXT)
    ]
)

# Add data (automatically vectorized)
collection.data.insert({
    "content": "Document content here",
    "source": "file1.txt"
})

# Search
response = collection.query.near_text(
    query="search query",
    limit=5
)

for obj in response.objects:
    print(obj.properties)

client.close()
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 16GB+ |
| Storage | 5GB | 100GB+ |
| CPU | 2 cores | 4+ cores |

### Pricing

**Free and Open Source** (BSD-3)

Managed service: [Weaviate Cloud](https://weaviate.io/pricing)

### Pros & Cons

**Pros:**
- Built-in ML pipelines
- GraphQL API
- Great for AI applications
- Good documentation
- Active development

**Cons:**
- More complex than ChromaDB
- Requires modules for full features
- Higher memory usage
- Docker required for full features

---

## Postgres + pgvector

**Vector similarity search in PostgreSQL**

[GitHub](https://github.com/pgvector/pgvector) | [Documentation](https://github.com/pgvector/pgvector/blob/master/README.md)

### Overview

pgvector adds vector similarity search to PostgreSQL, perfect if you're already using Postgres and want to add AI capabilities.

### Features

- **PostgreSQL Extension**: Native integration
- **SQL Interface**: Use familiar SQL
- **Exact & Approximate Search**: HNSW and IVFFlat indexes
- **Hybrid Queries**: Combine with relational data
- **ACID Transactions**: Full database guarantees
- **Existing Tooling**: Works with all Postgres tools

### Installation

```bash
# macOS
brew install pgvector

# Ubuntu
sudo apt install postgresql-16-pgvector

# Docker
docker run -p 5432:5432 -e POSTGRES_PASSWORD=postgres pgvector/pgvector:pg16
```

### Quick Start

```sql
-- Enable extension
CREATE EXTENSION vector;

-- Create table with vector column
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(384)
);

-- Insert with embedding
INSERT INTO documents (content, embedding)
VALUES ('Document content', '[0.1, 0.2, ...]');

-- Create index for fast search
CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops);

-- Query nearest neighbors
SELECT content, 1 - (embedding <=> '[0.1, 0.2, ...]') AS similarity
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 5;
```

### Python Usage

```python
import psycopg2
from pgvector.psycopg2 import register_vector

# Connect
conn = psycopg2.connect(database="mydb")
register_vector(conn)

cur = conn.cursor()

# Search
embedding = [0.1, 0.2, ...]  # Your query embedding
cur.execute(
    "SELECT content FROM documents ORDER BY embedding <=> %s LIMIT 5",
    (embedding,)
)

results = cur.fetchall()
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| PostgreSQL | 12+ | 16+ |
| RAM | 4GB | 16GB+ |
| Storage | Based on data | SSD recommended |

### Pricing

**Free and Open Source** (PostgreSQL License)

### Pros & Cons

**Pros:**
- Use existing PostgreSQL
- SQL interface (familiar)
- ACID guarantees
- Combine with relational data
- Mature ecosystem

**Cons:**
- Requires PostgreSQL knowledge
- Less specialized than dedicated vector DBs
- Setup more complex
- Fewer AI-specific features

---

## Redis

**In-memory data store with vector search**

[Website](https://redis.io) | [GitHub](https://github.com/redis/redis) | [Vector Search Docs](https://redis.io/docs/interact/search-and-query/advanced-concepts/vectors/)

### Overview

Redis Stack adds vector search capabilities to the fast, in-memory Redis database. Excellent for caching embeddings and fast retrieval.

### Features

- **In-Memory Speed**: Microsecond latency
- **Vector Search**: KNN and range queries
- **Hybrid Search**: Vector + text + numeric
- **JSON Support**: Store complex documents
- **Pub/Sub**: Real-time updates
- **Clustering**: Scale horizontally

### Installation

```bash
# Docker (Redis Stack)
docker run -p 6379:6379 redis/redis-stack:latest

# Or install Redis with modules
redis-server --loadmodule /path/to/redisearch.so
```

### Quick Start

```python
from redis import Redis
from redis.commands.search.field import VectorField, TextField
from redis.commands.search.indexDefinition import IndexDefinition
from redis.commands.search.query import Query
import numpy as np

# Connect
r = Redis(host='localhost', port=6379)

# Create index
schema = [
    TextField("content"),
    VectorField("embedding",
        "HNSW", {
            "TYPE": "FLOAT32",
            "DIM": 384,
            "DISTANCE_METRIC": "COSINE"
        }
    )
]

r.ft("docs").create_index(schema, definition=IndexDefinition(prefix=["doc:"]))

# Add document
embedding = np.random.rand(384).astype(np.float32).tobytes()
r.hset("doc:1", mapping={
    "content": "Document content",
    "embedding": embedding
})

# Search
query_vector = np.random.rand(384).astype(np.float32).tobytes()
q = Query("*=>[KNN 5 @embedding $vec AS score]").sort_by("score").dialect(2)
results = r.ft("docs").search(q, query_params={"vec": query_vector})

for doc in results.docs:
    print(doc.content, doc.score)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 16GB+ |
| Storage | 1GB | Based on data |
| Redis | 7.2+ | Latest |

### Pricing

**Free and Open Source** (BSD-3)

Managed: [Redis Cloud](https://redis.com/cloud/)

### Pros & Cons

**Pros:**
- Extremely fast (in-memory)
- Great for caching
- Hybrid search capabilities
- Familiar Redis interface
- Good for real-time apps

**Cons:**
- Data must fit in memory
- Less optimized for pure vector search
- More complex setup for vectors
- Persistence requires configuration

---

## LocalRecall

**Local semantic search and retrieval**

[GitHub](https://github.com/localrecall/localrecall)

### Overview

LocalRecall focuses specifically on local semantic search and knowledge retrieval, designed for personal knowledge management.

### Features

- **Semantic Search**: Find by meaning
- **Local Storage**: All data on disk
- **Multiple Formats**: Support various document types
- **Privacy First**: No external calls
- **CLI Interface**: Command-line usage
- **Integration Ready**: API for other apps

### Installation

```bash
pip install localrecall
```

### Quick Start

```bash
# Index documents
localrecall index ./documents

# Search
localrecall search "your query"

# Interactive mode
localrecall interactive
```

### Python API

```python
from localrecall import LocalRecall

# Initialize
lr = LocalRecall("./my_knowledge_base")

# Add documents
lr.add("path/to/document.pdf")
lr.add("path/to/folder")

# Search
results = lr.search("what is machine learning?", top_k=5)

for result in results:
    print(result.content, result.score)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4GB | 8GB+ |
| Storage | 1GB | 20GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (MIT)

### Pros & Cons

**Pros:**
- Simple, focused tool
- Good for personal use
- Privacy-focused
- Easy setup

**Cons:**
- Less feature-rich
- Smaller community
- Limited scale
- Fewer integrations

---

## Comparison Table

| Feature | ChromaDB | Milvus | Weaviate | pgvector | Redis |
|---------|----------|--------|----------|----------|-------|
| **Ease of Setup** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Performance** | Good | Excellent | Good | Good | Excellent |
| **Scale** | Small-Medium | Large | Medium-Large | Medium | Medium |
| **Built-in Embedding** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Hybrid Search** | Basic | ✅ | ✅ | ✅ | ✅ |
| **SQL/Relational** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **GPU Accel** | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Best For** | Getting Started | Production | AI Apps | Postgres Users | Fast Caching |

---

## Choosing a Vector Database

### For Getting Started
**ChromaDB** - Simplest setup, great documentation, built-in embeddings.

### For Production Scale
**Milvus** - Battle-tested, high performance, many index types.

### For AI Applications
**Weaviate** - Built-in ML pipelines, GraphQL, generative search.

### For Existing PostgreSQL
**pgvector** - Add vectors to your existing database, SQL interface.

### For Speed/Caching
**Redis** - Microsecond latency, great for real-time applications.

### For Personal Knowledge
**LocalRecall** - Simple, focused on local knowledge management.

---

[Back to Main README](../README.md)
