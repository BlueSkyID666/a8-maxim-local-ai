# Setup Guides for Local AI

> Platform-specific installation and configuration guides.

## Table of Contents

- [macOS Setup](#macos-setup)
- [Windows Setup](#windows-setup)
- [Linux Setup](#linux-setup)
- [GPU Acceleration](#gpu-acceleration)
- [Docker Setup](#docker-setup)
- [Troubleshooting](#troubleshooting)

---

## macOS Setup

### Prerequisites

- macOS 13 (Ventura) or later
- Homebrew installed
- 16GB+ RAM recommended for 7B models

### 1. Install Ollama

```bash
# Using Homebrew
brew install ollama

# Or direct download
curl -fsSL https://ollama.com/install.sh | sh
```

### 2. Start Ollama Service

```bash
# Start in background
ollama serve &

# Or use launchd (auto-start on boot)
brew services start ollama
```

### 3. Pull a Model

```bash
# Recommended starter model
ollama pull llama3.2

# For limited RAM (8GB)
ollama pull phi3:mini
```

### 4. Test

```bash
ollama run llama3.2 "Hello, are you running locally?"
```

### 5. Add Open WebUI (Optional)

```bash
# Install Docker Desktop first
brew install --cask docker

# Run Open WebUI
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

### Apple Silicon Optimization

Your Mac automatically uses Metal GPU acceleration. To verify:

```bash
# Check GPU usage while running
ollama run llama3.2
# In another terminal:
sudo powermetrics --samplers gpu_power
```

### Complete macOS Stack

```bash
# Install everything
brew install ollama
brew install --cask lm-studio
brew install --cask docker

# Python tools
pip install chromadb llama-index langchain

# Start services
ollama serve &
docker run -d -p 3000:8080 --name open-webui ghcr.io/open-webui/open-webui:main
```

---

## Windows Setup

### Prerequisites

- Windows 10/11 (64-bit)
- 16GB+ RAM recommended
- NVIDIA GPU recommended (RTX series)

### 1. Install Ollama

```powershell
# Using winget
winget install Ollama.Ollama

# Or download from https://ollama.com/download/windows
```

### 2. Start Ollama

Ollama runs as a service after installation. Check system tray for icon.

```powershell
# Verify it's running
curl http://localhost:11434
```

### 3. Pull a Model

```powershell
ollama pull llama3.2
```

### 4. Install LM Studio (Alternative)

1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Run installer
3. Launch and download models from Discover tab

### 5. Docker Desktop (Optional)

```powershell
# Install
winget install Docker.DockerDesktop

# After restart, run Open WebUI
docker run -d -p 3000:8080 --name open-webui ghcr.io/open-webui/open-webui:main
```

### NVIDIA GPU Setup

```powershell
# 1. Install CUDA Toolkit 12.x
# Download from https://developer.nvidia.com/cuda-downloads

# 2. Install cuDNN
# Download from https://developer.nvidia.com/cudnn

# 3. Verify installation
nvidia-smi
```

### Python Environment

```powershell
# Install Python from Microsoft Store or python.org
# Then install tools
pip install chromadb llama-index langchain

# Verify
python -c "import chromadb; print('ChromaDB installed')"
```

---

## Linux Setup

### Prerequisites

- Ubuntu 20.04+ or similar
- 16GB+ RAM recommended
- NVIDIA GPU with CUDA support (optional)

### 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 2. Start Service

```bash
# Start with systemd
sudo systemctl start ollama
sudo systemctl enable ollama  # Auto-start on boot

# Or manually
ollama serve &
```

### 3. Pull Model

```bash
ollama pull llama3.2
```

### 4. Docker Setup

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in

# Run Open WebUI
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

### NVIDIA GPU Setup

```bash
# Add NVIDIA repository
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/libnvidia-container/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Install
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Test
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

### AMD GPU Setup (ROCm)

```bash
# For AMD GPUs, use ROCm
# See: https://rocm.docs.amd.com/projects/install-on-linux/en/latest/

# Ollama with ROCm
docker run -d --device /dev/kfd --device /dev/dri \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  --name ollama \
  ollama/ollama:rocm
```

### Complete Linux Stack

```bash
# Docker Compose stack
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama

volumes:
  ollama:
  open-webui:
EOF

docker-compose up -d
```

---

## GPU Acceleration

### NVIDIA Configuration

#### Verify Installation
```bash
# Check GPU
nvidia-smi

# Check CUDA version
nvcc --version
```

#### Ollama GPU Settings
```bash
# Ollama auto-detects GPUs
# To restrict to specific GPU:
CUDA_VISIBLE_DEVICES=0 ollama serve
```

#### Memory Management
```bash
# For multiple models, set memory fraction
# In environment or Ollama config
OLLAMA_MAX_LOADED_MODELS=2
OLLAMA_NUM_PARALLEL=4
```

### AMD Configuration

```bash
# Set HSA_OVERRIDE_GFX_VERSION for unsupported GPUs
export HSA_OVERRIDE_GFX_VERSION=10.3.0

# Run Ollama with ROCm
ollama serve
```

### Apple Silicon Configuration

Metal acceleration is automatic. Optimize with:

```bash
# Set higher memory limit
OLLAMA_MAX_VRAM=12  # GB
ollama serve
```

---

## Docker Setup

### Basic Docker Installation

```bash
# macOS/Windows: Install Docker Desktop
# Linux:
curl -fsSL https://get.docker.com | sh
```

### Docker Compose for Complete Stack

```yaml
# complete-stack.yml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    volumes:
      - webui_data:/app/backend/data
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama
    restart: unless-stopped

  chromadb:
    image: chromadb/chroma
    ports:
      - "8000:8000"
    volumes:
      - chroma_data:/chroma/chroma
    restart: unless-stopped

  anythingllm:
    image: mintplexlabs/anythingllm
    ports:
      - "3001:3001"
    volumes:
      - anythingllm_data:/app/server/storage
    cap_add:
      - SYS_ADMIN
    restart: unless-stopped

volumes:
  ollama_data:
  webui_data:
  chroma_data:
  anythingllm_data:
```

```bash
# Run stack
docker-compose -f complete-stack.yml up -d

# Pull models
docker exec -it ollama ollama pull llama3.2
```

---

## Troubleshooting

### Common Issues

#### Ollama Won't Start
```bash
# Check if port is in use
lsof -i :11434

# Kill existing process
pkill ollama

# Start fresh
ollama serve
```

#### Out of Memory
```bash
# Use smaller model
ollama pull phi3:mini

# Or higher quantization
ollama pull llama3.1:8b-q4_K_M

# Reduce context length
# Create Modelfile with lower context
```

#### Slow Inference
```bash
# Verify GPU is being used
# During inference:
nvidia-smi  # Should show ollama using GPU

# If not, reinstall with CUDA support
curl -fsSL https://ollama.com/install.sh | sh
```

#### Docker Issues
```bash
# Permission denied
sudo usermod -aG docker $USER
# Log out and back in

# Cannot connect to Ollama from container
# Use host.docker.internal instead of localhost
# Or use --network host
```

#### Model Download Fails
```bash
# Clear partial download
rm -rf ~/.ollama/models/blobs/*

# Retry
ollama pull llama3.2
```

### Checking Logs

```bash
# Ollama logs
journalctl -u ollama -f

# Docker logs
docker logs ollama -f

# Open WebUI logs
docker logs open-webui -f
```

### Performance Optimization

```bash
# Set environment variables
export OLLAMA_NUM_PARALLEL=4        # Parallel requests
export OLLAMA_MAX_LOADED_MODELS=2   # Models in memory
export OLLAMA_KEEP_ALIVE=5m         # Keep model loaded

# Start with these settings
ollama serve
```

---

## Quick Reference Commands

### Ollama
```bash
ollama list              # List downloaded models
ollama ps                # Show running models
ollama rm <model>        # Delete model
ollama show <model>      # Show model info
ollama cp <src> <dst>    # Copy/rename model
```

### Docker
```bash
docker ps                           # Running containers
docker-compose up -d                # Start stack
docker-compose down                 # Stop stack
docker-compose logs -f              # View logs
docker exec -it <container> sh      # Shell into container
```

### Testing
```bash
# Test Ollama API
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Hi"
}'

# Test Open WebUI
curl http://localhost:3000/health
```

---

[Back to Main README](../README.md)
