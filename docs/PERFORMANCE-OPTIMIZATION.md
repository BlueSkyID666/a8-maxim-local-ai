# Performance Optimization for Local AI

> Tips and techniques for faster inference and better resource utilization.

## Table of Contents

- [Quantization Optimization](#quantization-optimization)
- [Memory Management](#memory-management)
- [GPU Optimization](#gpu-optimization)
- [Caching Strategies](#caching-strategies)
- [Batch Processing](#batch-processing)
- [Model Selection](#model-selection)
- [System Tuning](#system-tuning)

---

## Quantization Optimization

### Choosing the Right Quantization

| Your Priority | Quantization | Model | Expected Speed |
|---------------|--------------|-------|----------------|
| Maximum Speed | Q4_K_M | 3B | Fastest |
| Balanced | Q5_K_M | 7B | Good |
| Quality | Q8_0 | 7B | Moderate |
| Best Quality | F16 | 7B | Slowest |

```bash
# For speed
ollama pull llama3.2:3b-q4_K_M

# For balance
ollama pull llama3.1:8b-q5_K_M

# For quality
ollama pull llama3.1:8b-q8_0
```

### Custom Quantization

```dockerfile
# Modelfile for custom quantization
FROM llama3.1

# Reduce context for speed
PARAMETER num_ctx 2048

# Use specific quantization
PARAMETER num_gpu 99  # Use all GPU layers
```

```bash
ollama create my-fast-model -f Modelfile
```

---

## Memory Management

### Ollama Memory Settings

```bash
# Environment variables
export OLLAMA_NUM_PARALLEL=4        # Concurrent requests
export OLLAMA_MAX_LOADED_MODELS=1   # Models in memory
export OLLAMA_KEEP_ALIVE=5m         # Keep model loaded
export OLLAMA_MAX_QUEUE=512         # Request queue size

ollama serve
```

### Context Window Optimization

Smaller context = less memory and faster inference:

```dockerfile
# Modelfile
FROM llama3.2

# Reduce from default 4096
PARAMETER num_ctx 2048  # Halves memory for context
```

### Memory Monitoring

```bash
# Watch memory during inference
watch -n 1 'free -h && echo "---" && nvidia-smi --query-gpu=memory.used,memory.total --format=csv'
```

### Offloading Strategies

```bash
# Partial GPU offloading for large models
# Set number of layers on GPU
ollama run llama3.1:70b --num-gpu 30  # Only 30 layers on GPU
```

---

## GPU Optimization

### Maximize GPU Utilization

```bash
# Check current usage
nvidia-smi dmon -s u

# Set compute mode to exclusive
sudo nvidia-smi -c 3

# Set persistence mode
sudo nvidia-smi -pm 1
```

### Multi-GPU Setup

```bash
# Use specific GPU
CUDA_VISIBLE_DEVICES=0 ollama serve

# Multiple GPUs
CUDA_VISIBLE_DEVICES=0,1 ollama serve
```

### Flash Attention

Flash Attention reduces memory usage and increases speed:

```python
# Most modern tools enable automatically
# Verify in logs:
# "Using Flash Attention 2.0"
```

### GPU Memory Optimization

```bash
# Clear GPU cache
nvidia-smi --gpu-reset

# Set memory growth (TensorFlow)
# Prevents allocating all VRAM at once
```

---

## Caching Strategies

### Prompt Caching

Cache frequently used prompts:

```python
import hashlib
import json
import os

CACHE_DIR = "./prompt_cache"

def cached_generate(prompt, model="llama3.2"):
    # Create cache key
    cache_key = hashlib.md5(f"{model}:{prompt}".encode()).hexdigest()
    cache_file = f"{CACHE_DIR}/{cache_key}.json"

    # Check cache
    if os.path.exists(cache_file):
        with open(cache_file) as f:
            return json.load(f)["response"]

    # Generate
    response = call_ollama(prompt, model)

    # Cache result
    os.makedirs(CACHE_DIR, exist_ok=True)
    with open(cache_file, "w") as f:
        json.dump({"prompt": prompt, "response": response}, f)

    return response
```

### Embedding Cache

```python
import chromadb
from functools import lru_cache

# In-memory LRU cache
@lru_cache(maxsize=10000)
def get_embedding(text):
    # Generate embedding
    response = requests.post(
        "http://localhost:11434/api/embeddings",
        json={"model": "nomic-embed-text", "prompt": text}
    )
    return tuple(response.json()["embedding"])  # Tuple for hashability
```

### Redis for Token Caching

```python
import redis
import json

r = redis.Redis(host='localhost', port=6379, db=0)

def cached_completion(prompt, ttl=3600):
    cache_key = f"completion:{hash(prompt)}"

    # Check cache
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    # Generate
    response = call_ollama(prompt)

    # Cache with TTL
    r.setex(cache_key, ttl, json.dumps(response))

    return response
```

---

## Batch Processing

### Parallel Requests

```python
import asyncio
import aiohttp

async def batch_generate(prompts, model="llama3.2"):
    async with aiohttp.ClientSession() as session:
        tasks = []
        for prompt in prompts:
            task = session.post(
                'http://localhost:11434/api/generate',
                json={'model': model, 'prompt': prompt, 'stream': False}
            )
            tasks.append(task)

        responses = await asyncio.gather(*tasks)
        results = []
        for resp in responses:
            data = await resp.json()
            results.append(data['response'])

        return results

# Usage
prompts = ["Question 1", "Question 2", "Question 3"]
results = asyncio.run(batch_generate(prompts))
```

### Batch Embeddings

```python
async def batch_embed(texts, batch_size=32):
    embeddings = []

    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]

        tasks = []
        async with aiohttp.ClientSession() as session:
            for text in batch:
                task = session.post(
                    'http://localhost:11434/api/embeddings',
                    json={'model': 'nomic-embed-text', 'prompt': text}
                )
                tasks.append(task)

            responses = await asyncio.gather(*tasks)
            for resp in responses:
                data = await resp.json()
                embeddings.append(data['embedding'])

    return embeddings
```

### Queue-Based Processing

```python
from queue import Queue
from threading import Thread
import requests

class BatchProcessor:
    def __init__(self, num_workers=4):
        self.queue = Queue()
        self.results = {}
        self.workers = []

        for _ in range(num_workers):
            worker = Thread(target=self._worker)
            worker.daemon = True
            worker.start()
            self.workers.append(worker)

    def _worker(self):
        while True:
            task_id, prompt = self.queue.get()
            response = requests.post(
                'http://localhost:11434/api/generate',
                json={'model': 'llama3.2', 'prompt': prompt, 'stream': False}
            )
            self.results[task_id] = response.json()['response']
            self.queue.task_done()

    def process(self, prompts):
        for i, prompt in enumerate(prompts):
            self.queue.put((i, prompt))

        self.queue.join()
        return [self.results[i] for i in range(len(prompts))]
```

---

## Model Selection

### Speed vs Quality Trade-offs

| Use Case | Model | Speed | Quality |
|----------|-------|-------|---------|
| Quick chat | phi3:mini | Fast | Good |
| General use | llama3.2:3b | Fast | Better |
| Complex tasks | llama3.1:8b | Medium | High |
| Best quality | mistral | Medium | High |

### Specialized Models

```bash
# For code - faster than general models on code tasks
ollama pull deepseek-coder:6.7b

# For embeddings - optimized for speed
ollama pull nomic-embed-text

# For reasoning - efficient at reasoning
ollama pull deepseek-r1:7b
```

### Model Comparison Script

```python
import time
import requests

def benchmark_model(model, prompt, iterations=10):
    times = []

    for _ in range(iterations):
        start = time.time()
        requests.post(
            'http://localhost:11434/api/generate',
            json={'model': model, 'prompt': prompt, 'stream': False}
        )
        times.append(time.time() - start)

    return {
        'model': model,
        'avg_time': sum(times) / len(times),
        'min_time': min(times),
        'max_time': max(times)
    }

# Compare models
models = ['phi3:mini', 'llama3.2:3b', 'mistral']
prompt = "Explain quantum computing in one paragraph."

for model in models:
    print(benchmark_model(model, prompt))
```

---

## System Tuning

### Linux Performance Tuning

```bash
# Increase file descriptors
ulimit -n 65536

# Optimize for performance
echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Disable swap for better performance
sudo swapoff -a  # Only if you have enough RAM!

# Set nice value for Ollama
sudo renice -n -10 $(pgrep ollama)
```

### macOS Performance

```bash
# Keep system awake during long operations
caffeinate -i ollama serve &

# Check thermal throttling
sudo powermetrics --samplers smc
```

### Windows Performance

```powershell
# Set high performance power plan
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

# Set process priority
Get-Process ollama | ForEach-Object {$_.PriorityClass = 'High'}
```

### I/O Optimization

```bash
# Use SSD for model storage
# Check disk speed
hdparm -Tt /dev/sda

# For NVMe
fio --name=random-read --ioengine=libaio --iodepth=32 \
    --rw=randread --bs=4k --direct=1 --size=1G --numjobs=4
```

---

## Monitoring Performance

### Real-time Metrics

```python
import time
import psutil
import GPUtil

def monitor_inference():
    while True:
        # CPU usage
        cpu = psutil.cpu_percent(interval=1)

        # Memory usage
        mem = psutil.virtual_memory()

        # GPU usage
        gpus = GPUtil.getGPUs()

        print(f"CPU: {cpu}% | RAM: {mem.percent}%", end="")
        if gpus:
            print(f" | GPU: {gpus[0].load*100:.1f}% | VRAM: {gpus[0].memoryUsed}MB")
        else:
            print()

        time.sleep(1)
```

### Token Speed Measurement

```python
def measure_tokens_per_second(model, prompt):
    start = time.time()

    response = requests.post(
        'http://localhost:11434/api/generate',
        json={
            'model': model,
            'prompt': prompt,
            'stream': False,
            'options': {'num_predict': 100}
        }
    )

    elapsed = time.time() - start
    tokens = len(response.json()['response'].split())

    return tokens / elapsed
```

---

## Quick Optimization Checklist

### For Maximum Speed

- [ ] Use Q4_K_M quantization
- [ ] Reduce context window to 2048
- [ ] Enable Flash Attention
- [ ] Use GPU if available
- [ ] Enable prompt caching
- [ ] Use async/batch processing
- [ ] Choose smaller model (3B)

### For Maximum Quality

- [ ] Use Q8_0 or F16 quantization
- [ ] Use larger context window
- [ ] Choose larger model (7B-13B)
- [ ] Enable all GPU layers
- [ ] Disable time limits

### For Resource Constrained

- [ ] Use Q4 or Q3 quantization
- [ ] Minimal context window
- [ ] Choose smallest model (1B-3B)
- [ ] Enable CPU only if low VRAM
- [ ] Aggressive caching

---

[Back to Main README](../README.md)
