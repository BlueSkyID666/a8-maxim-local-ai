# Models Guide for Local AI

> Choosing and optimizing models for local deployment.

## Table of Contents

- [Popular Local Models](#popular-local-models)
- [Model Families](#model-families)
- [Quantization Guide](#quantization-guide)
- [Model Selection by Use Case](#model-selection-by-use-case)
- [Hardware Requirements](#hardware-requirements)
- [Performance Benchmarks](#performance-benchmarks)

---

## Popular Local Models

### Llama Family (Meta)

The most popular open-weight models for local use.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| Llama 3.2 1B | 1B | Mobile, edge devices | 2GB |
| Llama 3.2 3B | 3B | Light tasks, fast inference | 4GB |
| Llama 3.1 8B | 8B | General purpose | 6GB |
| Llama 3.1 70B | 70B | Complex reasoning | 40GB |

```bash
# Ollama
ollama pull llama3.2
ollama pull llama3.1:8b
ollama pull llama3.1:70b
```

### Mistral / Mixtral (Mistral AI)

Efficient models with strong reasoning capabilities.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| Mistral 7B | 7B | General purpose | 6GB |
| Mixtral 8x7B | 46.7B (12.9B active) | Complex tasks | 24GB |
| Mistral Small | 22B | Balanced performance | 16GB |

```bash
ollama pull mistral
ollama pull mixtral
```

### DeepSeek

Strong reasoning and coding models.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| DeepSeek R1 Distill 1.5B | 1.5B | Light reasoning | 2GB |
| DeepSeek R1 Distill 7B | 7B | Reasoning tasks | 6GB |
| DeepSeek R1 Distill 14B | 14B | Complex reasoning | 10GB |
| DeepSeek R1 Distill 70B | 70B | Advanced reasoning | 40GB |
| DeepSeek Coder | 6.7B | Code generation | 6GB |

```bash
ollama pull deepseek-r1:7b
ollama pull deepseek-coder:6.7b
```

### Qwen (Alibaba)

Excellent multilingual and coding capabilities.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| Qwen 2.5 0.5B | 0.5B | Edge devices | 1GB |
| Qwen 2.5 3B | 3B | Fast inference | 4GB |
| Qwen 2.5 7B | 7B | General purpose | 6GB |
| Qwen 2.5 Coder | 7B | Code generation | 6GB |
| Qwen 2.5 72B | 72B | Complex tasks | 48GB |

```bash
ollama pull qwen2.5:7b
ollama pull qwen2.5-coder:7b
```

### Phi (Microsoft)

Small but capable models.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| Phi-3 Mini | 3.8B | Light tasks | 4GB |
| Phi-3 Small | 7B | General purpose | 6GB |
| Phi-3 Medium | 14B | Balanced | 10GB |
| Phi-4 | 14B | Latest, improved | 10GB |

```bash
ollama pull phi3
ollama pull phi4
```

### Gemma (Google)

Lightweight, efficient models.

| Model | Parameters | Use Case | Min VRAM |
|-------|------------|----------|----------|
| Gemma 2B | 2B | Edge devices | 3GB |
| Gemma 7B | 7B | General purpose | 6GB |
| Gemma 2 9B | 9B | Improved v2 | 7GB |
| Gemma 2 27B | 27B | Complex tasks | 18GB |

```bash
ollama pull gemma2:9b
ollama pull gemma2:27b
```

### Code-Specific Models

| Model | Parameters | Best For | Min VRAM |
|-------|------------|----------|----------|
| CodeLlama | 7B-34B | Code completion | 6-24GB |
| DeepSeek Coder | 1.3B-33B | Code generation | 2-24GB |
| Qwen Coder | 1.5B-32B | Multilingual code | 2-24GB |
| StarCoder | 3B-15B | Code completion | 4-10GB |

---

## Quantization Guide

Quantization reduces model size and memory requirements by using lower precision numbers.

### Quantization Levels

| Format | Bits | Size Reduction | Quality Loss | Use Case |
|--------|------|----------------|--------------|----------|
| F32 | 32 | None | None | Reference only |
| F16 | 16 | 50% | Minimal | High quality |
| Q8_0 | 8 | 75% | Very low | Best balance |
| Q6_K | 6 | 81% | Low | Good balance |
| Q5_K_M | 5 | 84% | Low-medium | Recommended |
| Q4_K_M | 4 | 87% | Medium | Most common |
| Q3_K_M | 3 | 90% | Medium-high | Limited RAM |
| Q2_K | 2 | 93% | High | Minimum RAM |

### GGUF Format

GGUF is the standard format for quantized models in llama.cpp and Ollama.

```bash
# Download specific quantization
ollama pull llama3.1:8b-q4_K_M
ollama pull llama3.1:8b-q8_0

# In LM Studio, look for:
# - Q4_K_M (4-bit, medium quality)
# - Q5_K_M (5-bit, better quality)
# - Q8_0 (8-bit, best quality)
```

### Memory Calculation

Approximate VRAM needed:
```
VRAM (GB) ≈ (Parameters in billions × Bits) / 8

Examples:
- 7B model Q4: (7 × 4) / 8 = 3.5GB VRAM
- 7B model Q8: (7 × 8) / 8 = 7GB VRAM
- 13B model Q4: (13 × 4) / 8 = 6.5GB VRAM
- 70B model Q4: (70 × 4) / 8 = 35GB VRAM
```

---

## Model Selection by Use Case

### General Chat

**Recommended**: Llama 3.2 3B or Llama 3.1 8B

```bash
ollama pull llama3.2:3b    # Fast, lightweight
ollama pull llama3.1:8b    # Better quality
```

### Code Generation

**Recommended**: DeepSeek Coder or Qwen Coder

```bash
ollama pull deepseek-coder:6.7b
ollama pull qwen2.5-coder:7b
```

### Reasoning Tasks

**Recommended**: DeepSeek R1 or Qwen 2.5

```bash
ollama pull deepseek-r1:7b
ollama pull qwen2.5:7b
```

### Creative Writing

**Recommended**: Llama 3.1 8B or Mistral 7B

```bash
ollama pull llama3.1:8b
ollama pull mistral
```

### Document Analysis

**Recommended**: Mistral 7B or Qwen 2.5 7B

```bash
ollama pull mistral
ollama pull qwen2.5:7b
```

### Multilingual

**Recommended**: Qwen 2.5 (best non-English support)

```bash
ollama pull qwen2.5:7b
```

### Edge/Mobile Devices

**Recommended**: Phi-3 Mini or Llama 3.2 1B

```bash
ollama pull phi3:mini
ollama pull llama3.2:1b
```

---

## Hardware Requirements

### By Model Size

| Model Size | Min RAM | Recommended RAM | GPU VRAM (Q4) |
|------------|---------|-----------------|---------------|
| 1-3B | 8GB | 16GB | 2-4GB |
| 7-8B | 16GB | 32GB | 6-8GB |
| 13-14B | 32GB | 64GB | 10-12GB |
| 30-34B | 64GB | 128GB | 20-24GB |
| 65-70B | 128GB | 256GB | 40-48GB |

### CPU vs GPU

**CPU Inference:**
- Slower but works on any machine
- Uses system RAM
- Good for small models (1-7B)
- AVX2 support important

**GPU Inference:**
- 10-100x faster
- Limited by VRAM
- Required for larger models
- Best experience overall

### Platform-Specific

#### Apple Silicon (M1/M2/M3/M4)

Unified memory allows larger models:

| Chip | Unified Memory | Max Model (Q4) |
|------|----------------|----------------|
| M1/M2 8GB | 8GB | 7B |
| M1/M2 16GB | 16GB | 13B |
| M1/M2 24GB | 24GB | 30B |
| M1/M2/M3 32GB | 32GB | 34B |
| M2/M3/M4 64GB | 64GB | 70B |
| M2/M3 Ultra 128GB | 128GB | 180B |

#### NVIDIA GPUs

| GPU | VRAM | Max Model (Q4) |
|-----|------|----------------|
| RTX 3060 | 12GB | 13B |
| RTX 3080 | 10GB | 13B |
| RTX 3090/4090 | 24GB | 34B |
| RTX 4080 | 16GB | 20B |
| A100 | 40-80GB | 70B+ |

#### AMD GPUs

| GPU | VRAM | Max Model (Q4) |
|-----|------|----------------|
| RX 6800 XT | 16GB | 20B |
| RX 7900 XTX | 24GB | 34B |
| MI250X | 128GB | 180B |

---

## Performance Benchmarks

### Tokens Per Second (Approximate)

| Model | CPU (i7) | M2 Pro | RTX 3090 | RTX 4090 |
|-------|----------|--------|----------|----------|
| Llama 3.2 1B | 30 | 100 | 150 | 200 |
| Llama 3.2 3B | 15 | 50 | 100 | 150 |
| Llama 3.1 8B | 5 | 25 | 60 | 100 |
| Mistral 7B | 5 | 25 | 60 | 100 |
| Llama 3.1 70B | - | 3 | 10 | 20 |

### Quality vs Speed Trade-offs

| Priority | Model Choice | Quantization |
|----------|--------------|--------------|
| Speed | Smaller (3B) | Q4_K_M |
| Balance | Medium (7B) | Q5_K_M |
| Quality | Larger (13B+) | Q8_0 |

---

## Embedding Models

For RAG and semantic search:

| Model | Dimensions | Performance | Size |
|-------|------------|-------------|------|
| nomic-embed-text | 768 | Good | 137MB |
| all-MiniLM-L6-v2 | 384 | Good | 90MB |
| bge-small-en-v1.5 | 384 | Good | 130MB |
| bge-base-en-v1.5 | 768 | Better | 440MB |
| bge-large-en-v1.5 | 1024 | Best | 1.3GB |
| mxbai-embed-large | 1024 | Excellent | 670MB |

```bash
# Ollama
ollama pull nomic-embed-text
ollama pull mxbai-embed-large
```

---

## Model Optimization Tips

### 1. Context Length

Longer context = more memory:
```
Memory ≈ Base + (Context Length × Hidden Size × Layers × 2)
```

Reduce context for faster inference:
```bash
# Ollama: Set in Modelfile
PARAMETER num_ctx 2048  # Instead of 4096
```

### 2. Batch Size

Increase for throughput, decrease for memory:
```python
# LocalAI config
"batch_size": 512,  # Higher = faster, more memory
```

### 3. Flash Attention

Enable for faster inference:
```bash
# Many tools enable automatically
# Check documentation for your runtime
```

### 4. Model Caching

Keep models in memory:
```bash
# Ollama
OLLAMA_KEEP_ALIVE=5m  # Keep loaded for 5 minutes
```

### 5. Streaming

Use streaming for better perceived performance:
```python
response = requests.post(
    'http://localhost:11434/api/generate',
    json={'model': 'llama3.2', 'prompt': prompt, 'stream': True}
)
```

---

## Recommended Starter Models

### For Getting Started
```bash
ollama pull llama3.2       # Best all-around
ollama pull phi3:mini      # Fast and light
ollama pull mistral        # Good quality
```

### For Coding
```bash
ollama pull deepseek-coder:6.7b
ollama pull qwen2.5-coder:7b
```

### For Reasoning
```bash
ollama pull deepseek-r1:7b
ollama pull qwen2.5:7b
```

### For Embeddings
```bash
ollama pull nomic-embed-text
ollama pull mxbai-embed-large
```

---

[Back to Main README](../README.md)
