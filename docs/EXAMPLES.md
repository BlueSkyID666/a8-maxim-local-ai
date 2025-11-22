# Examples - Real-World Local AI Implementations

> Practical examples of local AI applications you can build.

## Table of Contents

- [Local Chatbot with Memory](#local-chatbot-with-memory)
- [Document Q&A System](#document-qa-system)
- [Code Generation Assistant](#code-generation-assistant)
- [Automation Workflows](#automation-workflows)
- [Custom RAG Pipeline](#custom-rag-pipeline)
- [Multi-Agent System](#multi-agent-system)

---

## Local Chatbot with Memory

A chatbot that remembers conversation history and user preferences.

### Files

```
chatbot/
├── main.py
├── memory.py
└── requirements.txt
```

### requirements.txt

```
chromadb
requests
```

### memory.py

```python
import chromadb
from datetime import datetime
import json

class ChatMemory:
    def __init__(self, persist_dir="./chat_memory"):
        self.client = chromadb.PersistentClient(path=persist_dir)
        self.conversations = self.client.get_or_create_collection("conversations")
        self.preferences = self.client.get_or_create_collection("preferences")

    def add_message(self, role, content, session_id):
        """Store a message in conversation history."""
        self.conversations.add(
            documents=[content],
            metadatas=[{
                "role": role,
                "session_id": session_id,
                "timestamp": datetime.now().isoformat()
            }],
            ids=[f"{session_id}_{datetime.now().timestamp()}"]
        )

    def get_relevant_history(self, query, session_id, n_results=5):
        """Retrieve relevant conversation history."""
        results = self.conversations.query(
            query_texts=[query],
            where={"session_id": session_id},
            n_results=n_results
        )
        return results["documents"][0] if results["documents"] else []

    def store_preference(self, key, value, user_id):
        """Store user preference."""
        self.preferences.upsert(
            documents=[value],
            metadatas=[{"key": key, "user_id": user_id}],
            ids=[f"{user_id}_{key}"]
        )

    def get_preferences(self, user_id):
        """Get all user preferences."""
        results = self.preferences.get(
            where={"user_id": user_id}
        )
        prefs = {}
        for doc, meta in zip(results["documents"], results["metadatas"]):
            prefs[meta["key"]] = doc
        return prefs
```

### main.py

```python
import requests
from memory import ChatMemory
import uuid

class LocalChatbot:
    def __init__(self, model="llama3.2"):
        self.model = model
        self.memory = ChatMemory()
        self.session_id = str(uuid.uuid4())
        self.user_id = "default_user"

    def chat(self, user_message):
        # Store user message
        self.memory.add_message("user", user_message, self.session_id)

        # Get relevant history
        history = self.memory.get_relevant_history(user_message, self.session_id)

        # Get user preferences
        prefs = self.memory.get_preferences(self.user_id)

        # Build context
        context = f"""Previous relevant messages:
{chr(10).join(history)}

User preferences:
{prefs}

Current message: {user_message}"""

        # Generate response
        response = requests.post(
            'http://localhost:11434/api/generate',
            json={
                'model': self.model,
                'prompt': f"""You are a helpful assistant with memory of past conversations.

{context}

Respond helpfully and remember details for future reference.""",
                'stream': False
            }
        )

        assistant_message = response.json()['response']

        # Store assistant response
        self.memory.add_message("assistant", assistant_message, self.session_id)

        # Extract and store any preferences mentioned
        self._extract_preferences(user_message)

        return assistant_message

    def _extract_preferences(self, message):
        """Extract preferences from user message."""
        # Simple extraction - could use LLM for better extraction
        pref_keywords = ["prefer", "like", "favorite", "always", "never"]
        if any(kw in message.lower() for kw in pref_keywords):
            self.memory.store_preference(
                "stated_preference",
                message,
                self.user_id
            )

# Usage
if __name__ == "__main__":
    bot = LocalChatbot()

    print("Local Chatbot (type 'quit' to exit)")
    while True:
        user_input = input("You: ")
        if user_input.lower() == 'quit':
            break
        response = bot.chat(user_input)
        print(f"Bot: {response}\n")
```

---

## Document Q&A System

Query your documents using natural language.

### Files

```
doc_qa/
├── ingest.py
├── query.py
└── requirements.txt
```

### requirements.txt

```
chromadb
pypdf
requests
sentence-transformers
```

### ingest.py

```python
import chromadb
from pypdf import PdfReader
from sentence_transformers import SentenceTransformer
import os

class DocumentIngester:
    def __init__(self, persist_dir="./doc_db"):
        self.client = chromadb.PersistentClient(path=persist_dir)
        self.collection = self.client.get_or_create_collection(
            name="documents",
            metadata={"hnsw:space": "cosine"}
        )
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')

    def ingest_pdf(self, pdf_path):
        """Ingest a PDF file."""
        reader = PdfReader(pdf_path)
        filename = os.path.basename(pdf_path)

        chunks = []
        for i, page in enumerate(reader.pages):
            text = page.extract_text()
            # Simple chunking by paragraphs
            paragraphs = text.split('\n\n')
            for j, para in enumerate(paragraphs):
                if len(para.strip()) > 50:  # Skip short chunks
                    chunks.append({
                        'text': para.strip(),
                        'source': filename,
                        'page': i + 1,
                        'chunk': j
                    })

        # Generate embeddings
        texts = [c['text'] for c in chunks]
        embeddings = self.embedder.encode(texts).tolist()

        # Store in ChromaDB
        self.collection.add(
            documents=texts,
            embeddings=embeddings,
            metadatas=[{
                'source': c['source'],
                'page': c['page']
            } for c in chunks],
            ids=[f"{filename}_{i}" for i in range(len(chunks))]
        )

        print(f"Ingested {len(chunks)} chunks from {filename}")

    def ingest_directory(self, directory):
        """Ingest all PDFs in a directory."""
        for filename in os.listdir(directory):
            if filename.endswith('.pdf'):
                self.ingest_pdf(os.path.join(directory, filename))

# Usage
if __name__ == "__main__":
    ingester = DocumentIngester()
    ingester.ingest_directory("./documents")
```

### query.py

```python
import chromadb
from sentence_transformers import SentenceTransformer
import requests

class DocumentQA:
    def __init__(self, persist_dir="./doc_db", model="llama3.2"):
        self.client = chromadb.PersistentClient(path=persist_dir)
        self.collection = self.client.get_collection("documents")
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')
        self.model = model

    def query(self, question, n_results=5):
        """Query documents with a question."""
        # Embed question
        query_embedding = self.embedder.encode([question]).tolist()

        # Retrieve relevant chunks
        results = self.collection.query(
            query_embeddings=query_embedding,
            n_results=n_results
        )

        # Build context
        context_parts = []
        for doc, meta in zip(results['documents'][0], results['metadatas'][0]):
            context_parts.append(f"[Source: {meta['source']}, Page {meta['page']}]\n{doc}")

        context = "\n\n".join(context_parts)

        # Generate answer
        prompt = f"""Based on the following context, answer the question.
If the answer is not in the context, say "I don't have enough information."

Context:
{context}

Question: {question}

Answer:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.model, 'prompt': prompt, 'stream': False}
        )

        return {
            'answer': response.json()['response'],
            'sources': results['metadatas'][0]
        }

# Usage
if __name__ == "__main__":
    qa = DocumentQA()

    while True:
        question = input("\nQuestion (or 'quit'): ")
        if question.lower() == 'quit':
            break

        result = qa.query(question)
        print(f"\nAnswer: {result['answer']}")
        print(f"\nSources: {result['sources']}")
```

---

## Code Generation Assistant

Generate code from natural language descriptions.

```python
import requests
import re

class CodeAssistant:
    def __init__(self, model="deepseek-coder:6.7b"):
        self.model = model

    def generate_code(self, description, language="python"):
        """Generate code from description."""
        prompt = f"""Generate {language} code for the following task.
Only output the code, no explanations.

Task: {description}

```{language}"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={
                'model': self.model,
                'prompt': prompt,
                'stream': False,
                'options': {'stop': ['```']}
            }
        )

        code = response.json()['response']
        return code.strip()

    def explain_code(self, code):
        """Explain what code does."""
        prompt = f"""Explain what this code does in simple terms:

```
{code}
```

Explanation:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.model, 'prompt': prompt, 'stream': False}
        )

        return response.json()['response']

    def improve_code(self, code, improvements):
        """Improve code based on requirements."""
        prompt = f"""Improve this code with the following requirements:
{improvements}

Original code:
```
{code}
```

Improved code:
```"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={
                'model': self.model,
                'prompt': prompt,
                'stream': False,
                'options': {'stop': ['```']}
            }
        )

        return response.json()['response'].strip()

    def generate_tests(self, code):
        """Generate unit tests for code."""
        prompt = f"""Generate pytest unit tests for this code:

```python
{code}
```

Tests:
```python"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={
                'model': self.model,
                'prompt': prompt,
                'stream': False,
                'options': {'stop': ['```']}
            }
        )

        return response.json()['response'].strip()

# Usage
if __name__ == "__main__":
    assistant = CodeAssistant()

    # Generate code
    code = assistant.generate_code(
        "A function that calculates fibonacci numbers recursively with memoization"
    )
    print("Generated Code:")
    print(code)

    # Generate tests
    tests = assistant.generate_tests(code)
    print("\nGenerated Tests:")
    print(tests)
```

---

## Automation Workflows

Automated tasks using local AI.

### Email Summarizer

```python
import requests
import imaplib
import email

class EmailSummarizer:
    def __init__(self, model="llama3.2"):
        self.model = model

    def summarize_emails(self, emails):
        """Summarize a list of emails."""
        summaries = []

        for email_data in emails:
            prompt = f"""Summarize this email in 2-3 sentences:

Subject: {email_data['subject']}
From: {email_data['from']}
Body: {email_data['body'][:1000]}

Summary:"""

            response = requests.post(
                'http://localhost:11434/api/generate',
                json={'model': self.model, 'prompt': prompt, 'stream': False}
            )

            summaries.append({
                'subject': email_data['subject'],
                'from': email_data['from'],
                'summary': response.json()['response']
            })

        return summaries

    def categorize_email(self, email_data):
        """Categorize email by type."""
        prompt = f"""Categorize this email into one of: [urgent, meeting, info, spam, personal]

Subject: {email_data['subject']}
Body: {email_data['body'][:500]}

Category:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.model, 'prompt': prompt, 'stream': False}
        )

        return response.json()['response'].strip().lower()
```

### File Organizer

```python
import os
import shutil
import requests

class FileOrganizer:
    def __init__(self, model="llama3.2"):
        self.model = model

    def categorize_file(self, filename, content_preview=""):
        """Suggest category for a file."""
        prompt = f"""Suggest a folder category for this file.
Choose from: [documents, images, code, data, media, archives, other]

Filename: {filename}
Content preview: {content_preview[:200]}

Category:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.model, 'prompt': prompt, 'stream': False}
        )

        return response.json()['response'].strip().lower()

    def organize_directory(self, source_dir, dest_dir):
        """Organize files into categorized folders."""
        for filename in os.listdir(source_dir):
            filepath = os.path.join(source_dir, filename)
            if os.path.isfile(filepath):
                # Get content preview for text files
                preview = ""
                if filename.endswith(('.txt', '.md', '.py', '.js')):
                    with open(filepath) as f:
                        preview = f.read(500)

                category = self.categorize_file(filename, preview)
                category_dir = os.path.join(dest_dir, category)
                os.makedirs(category_dir, exist_ok=True)

                shutil.move(filepath, os.path.join(category_dir, filename))
                print(f"Moved {filename} -> {category}/")
```

---

## Custom RAG Pipeline

A complete RAG system with advanced features.

```python
import chromadb
import requests
from sentence_transformers import SentenceTransformer
from typing import List, Dict

class AdvancedRAG:
    def __init__(
        self,
        llm_model="llama3.2",
        embedding_model="all-MiniLM-L6-v2",
        persist_dir="./rag_db"
    ):
        self.llm_model = llm_model
        self.embedder = SentenceTransformer(embedding_model)
        self.client = chromadb.PersistentClient(path=persist_dir)
        self.collection = self.client.get_or_create_collection("rag_docs")

    def add_documents(self, documents: List[Dict]):
        """Add documents with chunking and metadata."""
        for doc in documents:
            chunks = self._chunk_text(doc['content'])

            for i, chunk in enumerate(chunks):
                embedding = self.embedder.encode([chunk]).tolist()[0]

                self.collection.add(
                    documents=[chunk],
                    embeddings=[embedding],
                    metadatas=[{
                        'source': doc.get('source', 'unknown'),
                        'chunk_index': i,
                        **doc.get('metadata', {})
                    }],
                    ids=[f"{doc.get('id', hash(doc['content']))}_{i}"]
                )

    def _chunk_text(self, text: str, chunk_size=500, overlap=50) -> List[str]:
        """Chunk text with overlap."""
        chunks = []
        start = 0
        while start < len(text):
            end = start + chunk_size
            chunk = text[start:end]

            # Try to break at sentence boundary
            if end < len(text):
                last_period = chunk.rfind('.')
                if last_period > chunk_size * 0.5:
                    chunk = chunk[:last_period + 1]
                    end = start + last_period + 1

            chunks.append(chunk)
            start = end - overlap

        return chunks

    def query(
        self,
        question: str,
        n_results: int = 5,
        rerank: bool = True,
        filter_metadata: Dict = None
    ) -> Dict:
        """Query with optional reranking."""
        # Retrieve candidates
        query_embedding = self.embedder.encode([question]).tolist()

        where_clause = filter_metadata if filter_metadata else None

        results = self.collection.query(
            query_embeddings=query_embedding,
            n_results=n_results * 2 if rerank else n_results,  # Get more for reranking
            where=where_clause
        )

        documents = results['documents'][0]
        metadatas = results['metadatas'][0]

        # Rerank using LLM
        if rerank and len(documents) > n_results:
            documents, metadatas = self._rerank(question, documents, metadatas, n_results)

        # Generate answer
        context = "\n\n".join([
            f"[{i+1}] {doc}" for i, doc in enumerate(documents)
        ])

        answer = self._generate_answer(question, context)

        return {
            'answer': answer,
            'sources': metadatas,
            'context': documents
        }

    def _rerank(self, question, documents, metadatas, n_results):
        """Rerank documents by relevance."""
        prompt = f"""Score each document's relevance to the question from 1-10.
Return only the scores as comma-separated numbers.

Question: {question}

Documents:
{chr(10).join([f'{i+1}. {doc[:200]}...' for i, doc in enumerate(documents)])}

Scores:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.llm_model, 'prompt': prompt, 'stream': False}
        )

        try:
            scores = [int(s.strip()) for s in response.json()['response'].split(',')]
            # Sort by score
            ranked = sorted(zip(scores, documents, metadatas), reverse=True)
            documents = [d for _, d, _ in ranked[:n_results]]
            metadatas = [m for _, _, m in ranked[:n_results]]
        except:
            # Fallback to original order
            documents = documents[:n_results]
            metadatas = metadatas[:n_results]

        return documents, metadatas

    def _generate_answer(self, question, context):
        """Generate answer from context."""
        prompt = f"""Answer the question based on the context provided.
If unsure, say so. Cite sources using [1], [2], etc.

Context:
{context}

Question: {question}

Answer:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': self.llm_model, 'prompt': prompt, 'stream': False}
        )

        return response.json()['response']

# Usage
if __name__ == "__main__":
    rag = AdvancedRAG()

    # Add documents
    rag.add_documents([
        {
            'id': 'doc1',
            'content': 'Your document content here...',
            'source': 'document.pdf',
            'metadata': {'author': 'John', 'date': '2024-01-01'}
        }
    ])

    # Query
    result = rag.query(
        "What is the main topic?",
        n_results=5,
        rerank=True
    )

    print(result['answer'])
```

---

## Multi-Agent System

Multiple AI agents collaborating on tasks.

```python
import requests
from dataclasses import dataclass
from typing import List

@dataclass
class Agent:
    name: str
    role: str
    system_prompt: str
    model: str = "llama3.2"

class MultiAgentSystem:
    def __init__(self):
        self.agents = {}
        self.conversation_history = []

    def add_agent(self, agent: Agent):
        """Add an agent to the system."""
        self.agents[agent.name] = agent

    def _call_agent(self, agent: Agent, message: str) -> str:
        """Call a single agent."""
        prompt = f"""{agent.system_prompt}

Conversation so far:
{chr(10).join([f"{m['agent']}: {m['message']}" for m in self.conversation_history[-5:]])}

Your turn to respond to: {message}

{agent.name}:"""

        response = requests.post(
            'http://localhost:11434/api/generate',
            json={'model': agent.model, 'prompt': prompt, 'stream': False}
        )

        return response.json()['response']

    def discuss(self, topic: str, rounds: int = 3) -> List[dict]:
        """Have agents discuss a topic."""
        self.conversation_history = []

        # Initial prompt
        current_message = f"Topic for discussion: {topic}"

        for round_num in range(rounds):
            for name, agent in self.agents.items():
                response = self._call_agent(agent, current_message)

                self.conversation_history.append({
                    'agent': name,
                    'message': response
                })

                current_message = response
                print(f"{name}: {response}\n")

        return self.conversation_history

    def get_consensus(self, topic: str) -> str:
        """Get agents to reach consensus."""
        # Have discussion
        self.discuss(topic, rounds=2)

        # Ask for consensus
        consensus_agent = Agent(
            name="Moderator",
            role="Summarizer",
            system_prompt="Summarize the key points of agreement from the discussion."
        )

        summary = self._call_agent(
            consensus_agent,
            "Please summarize the consensus from this discussion."
        )

        return summary

# Usage
if __name__ == "__main__":
    system = MultiAgentSystem()

    # Add specialized agents
    system.add_agent(Agent(
        name="Researcher",
        role="Research",
        system_prompt="You are a research expert. Focus on facts and evidence."
    ))

    system.add_agent(Agent(
        name="Critic",
        role="Critical Analysis",
        system_prompt="You are a critical thinker. Question assumptions and find flaws."
    ))

    system.add_agent(Agent(
        name="Innovator",
        role="Creative Solutions",
        system_prompt="You are creative. Propose novel solutions and ideas."
    ))

    # Have a discussion
    consensus = system.get_consensus(
        "How can we improve software documentation?"
    )

    print(f"\nConsensus: {consensus}")
```

---

[Back to Main README](../README.md)
