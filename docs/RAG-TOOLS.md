# RAG Tools - Retrieval-Augmented Generation

> Build document Q&A systems that run entirely on your local machine.

## Table of Contents

- [What is RAG?](#what-is-rag)
- [AnythingLLM](#anythingllm)
- [LocalGPT](#localgpt)
- [LlamaIndex](#llamaindex)
- [Haystack](#haystack)
- [LangChain](#langchain)
- [PrivateGPT](#privategpt)
- [Comparison Table](#comparison-table)

---

## What is RAG?

Retrieval-Augmented Generation (RAG) combines information retrieval with LLM generation to answer questions about your documents. The process:

1. **Ingest**: Load and chunk your documents
2. **Embed**: Convert chunks to vector embeddings
3. **Store**: Save embeddings in a vector database
4. **Query**: Convert question to embedding, find similar chunks
5. **Generate**: Send retrieved context + question to LLM

Benefits:
- Answer questions about your specific documents
- Reduce hallucinations with grounded responses
- Keep data private on local systems
- No need to fine-tune models

---

## AnythingLLM

**The all-in-one AI application for local documents**

[Website](https://anythingllm.com) | [GitHub](https://github.com/Mintplex-Labs/anything-llm) | [Documentation](https://docs.anythingllm.com)

### Overview

AnythingLLM is a full-featured desktop application that provides an all-in-one solution for chatting with your documents using any LLM.

### Features

- **Multi-LLM Support**: Ollama, LM Studio, LocalAI, OpenAI, Anthropic
- **Multiple Vector DBs**: Chroma, Pinecone, Milvus, Qdrant, Weaviate, LanceDB
- **Document Types**: PDF, TXT, DOCX, CSV, web pages, YouTube
- **Workspaces**: Organize documents by project
- **Multi-user**: Built-in user management
- **Agents**: Custom AI agents with tools
- **Desktop App**: Native applications for all platforms

### Installation

```bash
# Docker (recommended)
docker pull mintplexlabs/anythingllm
docker run -d -p 3001:3001 \
  --cap-add SYS_ADMIN \
  -v anythingllm:/app/server/storage \
  -v anythingllm-env:/app/server/.env \
  --name anythingllm \
  mintplexlabs/anythingllm

# Or download desktop app from https://anythingllm.com/download
```

### Quick Start

1. Launch AnythingLLM
2. Configure LLM (Settings → LLM → Choose Ollama)
3. Configure Vector DB (Settings → Vector Database → Choose Chroma)
4. Create a workspace
5. Upload documents
6. Start chatting!

### Configuration for Ollama

```yaml
# In Settings → LLM Preference
LLM Provider: Ollama
Ollama Base URL: http://localhost:11434
Model: llama3.2
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Docker | 4.0+ | Latest |

### Pricing

**Free and Open Source** (MIT License)

Cloud version available at [my.anythingllm.com](https://my.anythingllm.com)

### Pros & Cons

**Pros:**
- Complete all-in-one solution
- Beautiful UI
- Many integrations
- Active development
- Good documentation

**Cons:**
- Desktop app is Electron (resource heavy)
- Can be complex for simple use cases
- Some features require cloud providers

---

## LocalGPT

**Chat with your documents, 100% private**

[GitHub](https://github.com/PromptEngineer48/localGPT) | [Documentation](https://github.com/PromptEngineer48/localGPT/blob/main/README.md)

### Overview

LocalGPT is a privacy-focused solution for document Q&A that runs completely on your local machine using HuggingFace models.

### Features

- **100% Local**: No data leaves your machine
- **HuggingFace Models**: Support for many open models
- **GPU Acceleration**: CUDA and Metal support
- **Ingest Pipeline**: Built-in document processing
- **ChromaDB**: Local vector storage
- **Web UI**: Gradio interface included

### Installation

```bash
# Clone repository
git clone https://github.com/PromptEngineer48/localGPT.git
cd localGPT

# Create environment
conda create -n localgpt python=3.10
conda activate localgpt

# Install dependencies
pip install -r requirements.txt

# For CUDA
CMAKE_ARGS="-DLLAMA_CUBLAS=on" pip install llama-cpp-python --force-reinstall --no-cache-dir
```

### Quick Start

```bash
# Place documents in SOURCE_DOCUMENTS folder
cp your_documents.pdf SOURCE_DOCUMENTS/

# Ingest documents
python ingest.py

# Run with CLI
python run_localGPT.py

# Run with web UI
python run_localGPT_API.py
```

### Configuration

```python
# constants.py
EMBEDDING_MODEL_NAME = "hkunlp/instructor-large"
MODEL_ID = "TheBloke/Llama-2-7B-Chat-GGML"
MODEL_BASENAME = "llama-2-7b-chat.ggmlv3.q4_0.bin"
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 16GB | 32GB+ |
| VRAM | 6GB | 8GB+ |
| Storage | 20GB | 50GB+ |
| Python | 3.10 | 3.10 |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Complete privacy
- HuggingFace ecosystem
- GPU acceleration
- Simple architecture

**Cons:**
- More complex setup
- Limited model support
- Less polished UI
- Fewer features than alternatives

---

## LlamaIndex

**The data framework for LLM applications**

[Website](https://www.llamaindex.ai) | [GitHub](https://github.com/run-llama/llama_index) | [Documentation](https://docs.llamaindex.ai)

### Overview

LlamaIndex is a powerful framework for building RAG systems with extensive customization options. It's the go-to choice for developers building custom pipelines.

### Features

- **Data Connectors**: 100+ data sources
- **Index Types**: Vector, keyword, tree, knowledge graph
- **Query Engines**: Various retrieval strategies
- **Agent Framework**: Build LLM agents
- **Evaluation**: Built-in RAG evaluation tools
- **Observability**: Tracing and debugging

### Installation

```bash
pip install llama-index

# With local models
pip install llama-index-llms-ollama llama-index-embeddings-huggingface
```

### Quick Start (Local)

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

# Configure for local use
Settings.llm = Ollama(model="llama3.2", request_timeout=120.0)
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")

# Load documents
documents = SimpleDirectoryReader("./data").load_data()

# Create index
index = VectorStoreIndex.from_documents(documents)

# Query
query_engine = index.as_query_engine()
response = query_engine.query("What is this document about?")
print(response)
```

### Advanced Local Setup

```python
from llama_index.core import StorageContext, load_index_from_storage
from llama_index.vector_stores.chroma import ChromaVectorStore
import chromadb

# Use ChromaDB for persistence
db = chromadb.PersistentClient(path="./chroma_db")
collection = db.get_or_create_collection("documents")
vector_store = ChromaVectorStore(chroma_collection=collection)
storage_context = StorageContext.from_defaults(vector_store=vector_store)

# Build index with storage
index = VectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context
)

# Load later
index = load_index_from_storage(storage_context)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (MIT License)

Cloud service: [LlamaCloud](https://cloud.llamaindex.ai)

### Pros & Cons

**Pros:**
- Most flexible framework
- Excellent documentation
- Large ecosystem
- Active community
- Great for custom solutions

**Cons:**
- Steeper learning curve
- Need to build your own UI
- Many concepts to learn
- Can be overwhelming

---

## Haystack

**Build AI pipelines with composable components**

[Website](https://haystack.deepset.ai) | [GitHub](https://github.com/deepset-ai/haystack) | [Documentation](https://docs.haystack.deepset.ai)

### Overview

Haystack is a framework for building production-ready AI pipelines with a focus on modularity and composability.

### Features

- **Pipeline Architecture**: Composable components
- **Multi-modal**: Text, images, tables
- **RAG Components**: Readers, retrievers, rankers
- **Agent Support**: Build conversational agents
- **Evaluation**: Built-in evaluation framework
- **Production Ready**: Scale to production

### Installation

```bash
pip install haystack-ai

# With local models
pip install haystack-ai[inference]
```

### Quick Start (Local)

```python
from haystack import Pipeline, Document
from haystack.components.builders.prompt_builder import PromptBuilder
from haystack.components.generators import HuggingFaceLocalGenerator
from haystack.components.retrievers.in_memory import InMemoryBM25Retriever
from haystack.document_stores.in_memory import InMemoryDocumentStore

# Create document store
document_store = InMemoryDocumentStore()
document_store.write_documents([
    Document(content="Document 1 content"),
    Document(content="Document 2 content")
])

# Build pipeline
template = """
Given the following documents, answer the question.
Documents:
{% for doc in documents %}
    {{ doc.content }}
{% endfor %}

Question: {{question}}
Answer:
"""

pipe = Pipeline()
pipe.add_component("retriever", InMemoryBM25Retriever(document_store=document_store))
pipe.add_component("prompt_builder", PromptBuilder(template=template))
pipe.add_component("llm", HuggingFaceLocalGenerator(model="google/flan-t5-small"))

pipe.connect("retriever", "prompt_builder.documents")
pipe.connect("prompt_builder", "llm")

# Run
result = pipe.run({
    "retriever": {"query": "question here"},
    "prompt_builder": {"question": "question here"}
})

print(result["llm"]["replies"])
```

### With Ollama

```python
from haystack_integrations.components.generators.ollama import OllamaGenerator

generator = OllamaGenerator(
    model="llama3.2",
    url="http://localhost:11434/api/generate"
)

pipe.add_component("llm", generator)
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Clean pipeline architecture
- Production-focused
- Good multi-modal support
- Active development

**Cons:**
- Learning curve for pipelines
- Less local model support than LlamaIndex
- Need to build UI
- Documentation can be sparse

---

## LangChain

**Build applications with LLMs through composability**

[Website](https://www.langchain.com) | [GitHub](https://github.com/langchain-ai/langchain) | [Documentation](https://python.langchain.com)

### Overview

LangChain is one of the most popular frameworks for building LLM applications, with extensive integrations and a large community.

### Features

- **Chains**: Compose LLM calls and tools
- **Agents**: Autonomous decision-making
- **Memory**: Conversation history
- **Integrations**: 100+ integrations
- **LCEL**: LangChain Expression Language
- **LangSmith**: Debugging and monitoring

### Installation

```bash
pip install langchain

# Local components
pip install langchain-community langchain-chroma
```

### Quick Start (Local RAG)

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_community.llms import Ollama
from langchain.chains import RetrievalQA

# Load documents
loader = PyPDFLoader("document.pdf")
documents = loader.load()

# Split
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
texts = text_splitter.split_documents(documents)

# Create embeddings and store
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
vectorstore = Chroma.from_documents(
    texts,
    embeddings,
    persist_directory="./chroma_db"
)

# Create QA chain
llm = Ollama(model="llama3.2")
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever()
)

# Query
response = qa_chain.invoke("What is this document about?")
print(response["result"])
```

### With LCEL (Modern Approach)

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# Define prompt
template = """Answer based on context:
{context}

Question: {question}
"""
prompt = ChatPromptTemplate.from_template(template)

# Build chain with LCEL
chain = (
    {"context": vectorstore.as_retriever(), "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)

# Run
response = chain.invoke("What is this document about?")
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 5GB | 50GB+ |
| Python | 3.8+ | 3.10+ |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Largest ecosystem
- Most integrations
- Great documentation
- Large community
- Many examples

**Cons:**
- Can be over-abstracted
- Breaking changes between versions
- Many ways to do same thing
- Performance overhead

---

## PrivateGPT

**Interact with documents, 100% privately**

[GitHub](https://github.com/zylon-ai/private-gpt) | [Documentation](https://docs.privategpt.dev)

### Overview

PrivateGPT is a production-ready solution for private document interaction with a focus on API-first design.

### Features

- **Complete Privacy**: No data leaves your machine
- **API-First**: OpenAI-compatible API
- **UI Included**: Gradio-based interface
- **Multiple LLMs**: Ollama, llama.cpp support
- **Vector Stores**: Multiple options
- **Production Ready**: Designed for deployment

### Installation

```bash
# Clone
git clone https://github.com/zylon-ai/private-gpt
cd private-gpt

# Install with poetry
poetry install --extras "ui llms-ollama embeddings-huggingface vector-stores-chroma"

# Run
PGPT_PROFILES=ollama make run
```

### Configuration

```yaml
# settings-ollama.yaml
llm:
  mode: ollama
  model: llama3.2

embedding:
  mode: huggingface
  model: BAAI/bge-small-en-v1.5

vectorstore:
  database: chroma
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 16GB | 32GB+ |
| Storage | 20GB | 100GB+ |
| Python | 3.11 | 3.11 |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- API-first design
- Production-ready
- Good privacy focus
- Active development

**Cons:**
- More complex setup
- Specific Python version
- Poetry required
- Less flexible than frameworks

---

## Comparison Table

| Feature | AnythingLLM | LocalGPT | LlamaIndex | Haystack | LangChain | PrivateGPT |
|---------|-------------|----------|------------|----------|-----------|------------|
| **Ease of Setup** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **UI Included** | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **Local Models** | All | HF | All | HF/Ollama | All | Ollama |
| **Customization** | Medium | Low | High | High | High | Medium |
| **Production Ready** | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Best For** | All-in-one | Privacy | Developers | Pipelines | Ecosystem | API-first |

---

## Building a Simple Local RAG

Here's a minimal RAG setup using Ollama and ChromaDB:

```python
import chromadb
import requests

# Initialize ChromaDB
client = chromadb.PersistentClient(path="./my_rag_db")
collection = client.get_or_create_collection("documents")

# Add documents (with simple embedding via Ollama)
def get_embedding(text):
    response = requests.post(
        "http://localhost:11434/api/embeddings",
        json={"model": "nomic-embed-text", "prompt": text}
    )
    return response.json()["embedding"]

# Index a document
doc = "Your document content here"
embedding = get_embedding(doc)
collection.add(
    embeddings=[embedding],
    documents=[doc],
    ids=["doc1"]
)

# Query
def rag_query(question):
    # Get relevant documents
    q_embedding = get_embedding(question)
    results = collection.query(
        query_embeddings=[q_embedding],
        n_results=3
    )
    context = "\n".join(results["documents"][0])

    # Generate response
    prompt = f"""Based on this context:
{context}

Answer: {question}"""

    response = requests.post(
        "http://localhost:11434/api/generate",
        json={"model": "llama3.2", "prompt": prompt, "stream": False}
    )
    return response.json()["response"]

# Use it
answer = rag_query("What is discussed in the document?")
print(answer)
```

---

[Back to Main README](../README.md)
