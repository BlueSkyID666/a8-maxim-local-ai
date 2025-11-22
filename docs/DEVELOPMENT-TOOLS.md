# Development Tools for Local AI

> AI-powered coding assistants and development utilities that run offline.

## Table of Contents

- [Open Interpreter](#open-interpreter)
- [Cline / Roo](#cline--roo)
- [OpenHands](#openhands)
- [Goose](#goose)
- [Plandex](#plandex)
- [Aider](#aider)
- [Continue](#continue)
- [Comparison Table](#comparison-table)

---

## Open Interpreter

**Natural language code execution on your local machine**

[Website](https://openinterpreter.com) | [GitHub](https://github.com/OpenInterpreter/open-interpreter) | [Documentation](https://docs.openinterpreter.com)

### Overview

Open Interpreter allows you to run code through natural language commands. It can execute Python, shell commands, and interact with your system locally.

### Features

- **Natural Language Interface**: Describe tasks in plain English
- **Code Execution**: Run Python, JavaScript, Shell, and more
- **System Control**: File management, browser control, system commands
- **Local Mode**: Use Ollama or LM Studio for complete privacy
- **Interactive**: Conversational interface with context
- **Computer Use**: Control your computer through AI

### Installation

```bash
pip install open-interpreter
```

### Quick Start (Local)

```bash
# With Ollama
interpreter --local --model ollama/llama3.2

# With LM Studio
interpreter --local --api-base http://localhost:1234/v1

# Interactive mode
interpreter --local
```

### Python Usage

```python
from interpreter import interpreter

# Configure for local
interpreter.offline = True
interpreter.llm.model = "ollama/llama3.2"
interpreter.llm.api_base = "http://localhost:11434"

# Chat
interpreter.chat("Create a Python script that analyzes CSV data")

# Non-interactive
result = interpreter.chat("What files are in the current directory?", display=False)
```

### Configuration

```python
# ~/.interpreter/config.yaml
model: ollama/llama3.2
context_window: 4096
max_tokens: 2048
api_base: http://localhost:11434
offline: true
auto_run: false  # Require confirmation before running code
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Storage | 2GB | 10GB+ |
| Python | 3.10+ | 3.11 |

### Pricing

**Free and Open Source** (AGPL-3.0)

### Pros & Cons

**Pros:**
- Powerful code execution
- Great local model support
- Interactive conversation
- System control capabilities
- Active development

**Cons:**
- Can be risky (executes code)
- Requires careful prompting
- Local models less capable than cloud
- Learning curve for complex tasks

---

## Cline / Roo

**AI coding assistant for VS Code**

[Marketplace](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) | [GitHub](https://github.com/cline/cline)

### Overview

Cline (formerly Claude Dev) and its fork Roo are VS Code extensions that provide AI coding assistance with support for local models.

### Features

- **VS Code Integration**: Native editor experience
- **File Operations**: Create, edit, delete files
- **Terminal Access**: Run commands
- **Browser Control**: Web automation
- **Multi-model**: Supports Ollama, LM Studio, and cloud APIs
- **Task Management**: Track progress on complex tasks

### Installation

1. Open VS Code
2. Go to Extensions (Cmd/Ctrl + Shift + X)
3. Search "Cline" or "Roo"
4. Install and reload

### Configuration for Local

```json
// VS Code settings.json
{
  "cline.apiProvider": "ollama",
  "cline.ollamaModelId": "llama3.2",
  "cline.ollamaBaseUrl": "http://localhost:11434"
}
```

### Usage

1. Open command palette (Cmd/Ctrl + Shift + P)
2. Type "Cline: Open"
3. Describe your task
4. Review and approve actions

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| VS Code | 1.80+ | Latest |
| RAM | 8GB | 16GB+ |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Great VS Code integration
- Good for file operations
- Local model support
- Active development
- Visual diff for changes

**Cons:**
- VS Code only
- Local models less capable
- Can be slow with large codebases
- Token usage can be high

---

## OpenHands

**AI software developer with Docker support**

[Website](https://www.all-hands.dev) | [GitHub](https://github.com/All-Hands-AI/OpenHands) | [Documentation](https://docs.all-hands.dev)

### Overview

OpenHands (formerly OpenDevin) is an autonomous AI software developer that can write code, run commands, and browse the web.

### Features

- **Autonomous Agent**: Works on tasks independently
- **Docker Isolation**: Safe code execution
- **Web Browsing**: Research and information gathering
- **Multi-model**: Supports various LLM providers
- **Session Management**: Save and resume work
- **Multiple Agents**: Different agent architectures

### Installation

```bash
# Clone repository
git clone https://github.com/All-Hands-AI/OpenHands.git
cd OpenHands

# Using Docker (recommended)
docker-compose up
```

### Local Model Setup

```bash
# Set environment variables
export LLM_BASE_URL="http://localhost:11434"
export LLM_MODEL="ollama/llama3.2"

# Or in config.toml
[llm]
model = "ollama/llama3.2"
base_url = "http://localhost:11434"
```

### Usage

```bash
# Start the server
python -m openhands.server.listen

# Access web UI at http://localhost:3000
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 16GB | 32GB+ |
| Storage | 20GB | 50GB+ |
| Docker | Required | Required |

### Pricing

**Free and Open Source** (MIT License)

### Pros & Cons

**Pros:**
- Full autonomy for complex tasks
- Docker isolation for safety
- Web browsing capability
- Multiple agent architectures

**Cons:**
- Complex setup
- Resource intensive
- Local models struggle with complex tasks
- Still in active development

---

## Goose

**Block's extensible AI developer framework**

[GitHub](https://github.com/block/goose) | [Documentation](https://github.com/block/goose/blob/main/docs)

### Overview

Goose is an extensible Python framework by Block for building AI developer tools with a focus on customization and plugins.

### Features

- **Extensible**: Plugin architecture
- **Session Management**: Persistent conversations
- **Tool Support**: File editing, shell, web search
- **Local Models**: Ollama integration
- **Custom Tools**: Build your own capabilities
- **CLI Interface**: Terminal-based workflow

### Installation

```bash
pip install goose-ai
```

### Quick Start

```bash
# Configure for local
goose configure

# Start session
goose session start

# Or with specific model
goose session start --model ollama/llama3.2
```

### Configuration

```yaml
# ~/.config/goose/profiles.yaml
default:
  provider: ollama
  processor: llama3.2
  accelerator: llama3.2
  moderator: truncate
```

### Creating Custom Tools

```python
from goose.toolkit import Toolkit, tool

class MyToolkit(Toolkit):
    @tool
    def my_custom_tool(self, param: str) -> str:
        """Description of what this tool does."""
        # Implementation
        return result
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Python | 3.10+ | 3.11 |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Highly extensible
- Good plugin system
- Clean architecture
- Local model support

**Cons:**
- Newer, smaller community
- Less documentation
- CLI only (no GUI)
- Fewer built-in features

---

## Plandex

**AI coding engine for complex tasks**

[Website](https://plandex.ai) | [GitHub](https://github.com/plandex-ai/plandex) | [Documentation](https://docs.plandex.ai)

### Overview

Plandex is designed for complex, multi-file coding tasks that require planning and coordination.

### Features

- **Multi-file Changes**: Coordinate across files
- **Plans**: Break down complex tasks
- **Version Control**: Built-in versioning
- **Sandboxing**: Protected file system
- **Context Management**: Automatic context loading
- **Terminal UI**: Rich TUI interface

### Installation

```bash
# macOS/Linux
curl -sL https://plandex.ai/install.sh | bash

# Or with Go
go install github.com/plandex-ai/plandex/cmd/plandex@latest
```

### Local Model Setup

```bash
# Configure for Ollama
plandex set-model --endpoint http://localhost:11434 --model llama3.2

# Or in config
export PLANDEX_API_BASE=http://localhost:11434
export PLANDEX_MODEL=llama3.2
```

### Usage

```bash
# Start new plan
plandex new "Add user authentication"

# Add context
plandex add src/auth/*.js

# Tell Plandex what to do
plandex tell "Create JWT authentication middleware"

# Review changes
plandex diff

# Apply changes
plandex apply
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Go | 1.21+ | Latest |

### Pricing

**Free and Open Source** (AGPL-3.0)

### Pros & Cons

**Pros:**
- Great for complex tasks
- Good planning capability
- Version control built-in
- Nice TUI

**Cons:**
- Local models may struggle
- Learning curve
- Limited local model support
- Newer project

---

## Aider

**AI pair programming in your terminal**

[Website](https://aider.chat) | [GitHub](https://github.com/paul-gauthier/aider) | [Documentation](https://aider.chat/docs)

### Overview

Aider is a command-line tool for AI pair programming that integrates with git for safe, trackable changes.

### Features

- **Git Integration**: Automatic commits
- **Multi-file Editing**: Coordinate changes
- **Voice Mode**: Speak your requests
- **Local Models**: Ollama, LM Studio support
- **Architect Mode**: Planning + implementation
- **Image Support**: Analyze screenshots

### Installation

```bash
pip install aider-chat
```

### Quick Start (Local)

```bash
# With Ollama
aider --model ollama/llama3.2

# With LM Studio
aider --model lm-studio/model-name --api-base http://localhost:1234/v1

# Specify files
aider --model ollama/llama3.2 file1.py file2.py
```

### Configuration

```yaml
# ~/.aider.conf.yml
model: ollama/llama3.2
auto-commits: true
pretty: true
dark-mode: true
```

### Voice Mode

```bash
# Enable voice input
aider --voice --model ollama/llama3.2
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8GB | 16GB+ |
| Python | 3.9+ | 3.11 |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Excellent git integration
- Good local model support
- Voice input
- Clean CLI interface
- Architect mode for planning

**Cons:**
- CLI only
- Local models less capable
- Learning curve for commands
- Token-heavy for large files

---

## Continue

**Open-source AI code assistant for any IDE**

[Website](https://continue.dev) | [GitHub](https://github.com/continuedev/continue) | [Documentation](https://docs.continue.dev)

### Overview

Continue is an open-source code assistant that works with VS Code and JetBrains IDEs, with excellent local model support.

### Features

- **IDE Integration**: VS Code and JetBrains
- **Chat Interface**: In-IDE conversation
- **Autocomplete**: Tab-completion
- **Context**: @-mentions for files/docs
- **Local Models**: Ollama, LM Studio
- **Slash Commands**: Custom workflows

### Installation

1. Install from VS Code or JetBrains marketplace
2. Configure local model
3. Start using

### Configuration for Local

```json
// ~/.continue/config.json
{
  "models": [
    {
      "title": "Ollama Llama",
      "provider": "ollama",
      "model": "llama3.2"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Ollama Code",
    "provider": "ollama",
    "model": "codellama"
  }
}
```

### Usage

- `Cmd/Ctrl + L`: Open chat
- `Cmd/Ctrl + I`: Edit selection
- `Tab`: Accept autocomplete
- `@file`: Reference file in chat

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| IDE | VS Code 1.70+ / JetBrains 2023+ | Latest |
| RAM | 8GB | 16GB+ |

### Pricing

**Free and Open Source** (Apache 2.0)

### Pros & Cons

**Pros:**
- Great IDE integration
- Good local model support
- Tab autocomplete
- Active development
- JetBrains support

**Cons:**
- Autocomplete slower with local
- Configuration can be complex
- Context handling varies
- Resource usage

---

## Comparison Table

| Tool | Interface | Git Integration | Local Models | Autonomy | Best For |
|------|-----------|-----------------|--------------|----------|----------|
| Open Interpreter | CLI | ❌ | ✅ | High | System tasks |
| Cline/Roo | VS Code | ✅ | ✅ | Medium | VS Code users |
| OpenHands | Web | ✅ | ✅ | High | Complex projects |
| Goose | CLI | ❌ | ✅ | Medium | Extensibility |
| Plandex | TUI | ✅ | ⚠️ | High | Multi-file tasks |
| Aider | CLI | ✅✅ | ✅ | Medium | Pair programming |
| Continue | IDE | ❌ | ✅ | Low | Autocomplete |

---

## Recommended Local Model Setup

For development tools, use code-specialized models:

### For Ollama

```bash
# Code-specific models
ollama pull codellama:13b
ollama pull deepseek-coder:6.7b
ollama pull qwen2.5-coder:7b

# General purpose (also good)
ollama pull llama3.2
ollama pull mistral
```

### Model Selection by Task

| Task | Recommended Model |
|------|-------------------|
| Code generation | deepseek-coder, qwen2.5-coder |
| Code explanation | llama3.2, mistral |
| Debugging | codellama |
| Refactoring | qwen2.5-coder |
| Documentation | llama3.2 |

---

## Security Considerations

When using AI development tools locally:

1. **Review Before Execute**: Always review code before running
2. **Sandbox Environment**: Use Docker or VMs for risky operations
3. **Git Tracking**: Enable git integration for rollback
4. **Permission Limits**: Restrict file system access
5. **No Secrets**: Don't include API keys in prompts
6. **Local Only**: Disable telemetry and external calls

---

[Back to Main README](../README.md)
