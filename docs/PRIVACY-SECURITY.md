# Privacy & Security for Local AI

> Best practices for secure local AI deployments.

## Table of Contents

- [Benefits of Local AI](#benefits-of-local-ai)
- [Network Security](#network-security)
- [Data Protection](#data-protection)
- [API Security](#api-security)
- [Container Security](#container-security)
- [Compliance Considerations](#compliance-considerations)
- [Security Checklist](#security-checklist)

---

## Benefits of Local AI

### Data Never Leaves Your Machine

When running AI locally:

- **No network transmission**: Prompts and responses stay on your device
- **No cloud storage**: Your data isn't stored on external servers
- **No third-party access**: No vendors can access your data
- **No data mining**: Your usage patterns aren't collected

### Comparison: Local vs Cloud

| Aspect | Local AI | Cloud AI |
|--------|----------|----------|
| Data Location | Your machine | Provider's servers |
| Network | None required | Required |
| Privacy Policy | Your control | Provider's terms |
| Data Retention | Your choice | Provider's policy |
| Compliance | Full control | Shared responsibility |

---

## Network Security

### Default Configuration

Ollama and most local AI tools bind to `localhost` by default:

```bash
# Ollama default - only accessible locally
ollama serve  # Binds to 127.0.0.1:11434
```

### Firewall Configuration

#### macOS
```bash
# Check firewall status
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# Block incoming connections
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on
```

#### Linux (UFW)
```bash
# Default deny incoming
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow only localhost for Ollama
sudo ufw allow from 127.0.0.1 to any port 11434

sudo ufw enable
```

#### Windows
```powershell
# Block Ollama from external access
New-NetFirewallRule -DisplayName "Block Ollama External" `
  -Direction Inbound `
  -LocalPort 11434 `
  -Protocol TCP `
  -Action Block `
  -RemoteAddress Any

# Allow localhost
New-NetFirewallRule -DisplayName "Allow Ollama Localhost" `
  -Direction Inbound `
  -LocalPort 11434 `
  -Protocol TCP `
  -Action Allow `
  -RemoteAddress 127.0.0.1
```

### Network Isolation

#### Air-Gapped Deployment
```bash
# Pre-download models on connected machine
ollama pull llama3.2

# Copy model files to air-gapped machine
# Models stored in ~/.ollama/models

# Run completely offline
export OLLAMA_NOPRUNE=1
ollama serve
```

#### Docker Network Isolation
```yaml
# docker-compose.yml
services:
  ollama:
    image: ollama/ollama
    network_mode: "none"  # Complete isolation
    volumes:
      - ollama:/root/.ollama
```

---

## Data Protection

### Secure Storage

#### Encrypt Model Directory
```bash
# macOS - FileVault encrypts by default

# Linux - Use encrypted directory
sudo apt install ecryptfs-utils
ecryptfs-setup-private

# Store models in encrypted directory
mv ~/.ollama ~/Private/.ollama
ln -s ~/Private/.ollama ~/.ollama
```

#### Secure Permissions
```bash
# Restrict access to model directory
chmod 700 ~/.ollama
chmod 600 ~/.ollama/models/*

# For shared systems
sudo chown -R $USER:$USER ~/.ollama
```

### Memory Protection

```python
# Clear sensitive data from memory
import gc
import ctypes

def secure_clear(string):
    """Clear string from memory."""
    location = id(string)
    size = len(string)
    ctypes.memset(location, 0, size)
    del string
    gc.collect()

# Use for sensitive prompts
prompt = "sensitive data"
response = call_ollama(prompt)
secure_clear(prompt)
```

### Log Management

```bash
# Ollama logs location
~/.ollama/logs/

# Disable detailed logging
export OLLAMA_DEBUG=0

# Rotate and secure logs
sudo logrotate /etc/logrotate.d/ollama
```

---

## API Security

### Authentication

Ollama doesn't have built-in auth. Add a reverse proxy:

#### Nginx with Basic Auth
```nginx
# /etc/nginx/sites-available/ollama
server {
    listen 11435 ssl;
    server_name localhost;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    auth_basic "Ollama API";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:11434;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
# Create password file
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

#### Caddy with Auth
```caddyfile
# Caddyfile
localhost:11435 {
    basicauth {
        admin $2a$14$... # password hash
    }
    reverse_proxy localhost:11434
}
```

### Rate Limiting

```nginx
# Nginx rate limiting
limit_req_zone $binary_remote_addr zone=ollama:10m rate=10r/s;

server {
    location / {
        limit_req zone=ollama burst=20 nodelay;
        proxy_pass http://127.0.0.1:11434;
    }
}
```

### HTTPS/TLS

```bash
# Generate self-signed certificate for local use
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=localhost"

# Use with Docker
docker run -d -p 443:11434 \
  -v ./cert.pem:/etc/ssl/cert.pem:ro \
  -v ./key.pem:/etc/ssl/key.pem:ro \
  ollama/ollama
```

---

## Container Security

### Docker Security

#### Non-Root User
```dockerfile
# Custom Dockerfile
FROM ollama/ollama
USER 1000:1000
```

#### Read-Only Filesystem
```yaml
# docker-compose.yml
services:
  ollama:
    image: ollama/ollama
    read_only: true
    tmpfs:
      - /tmp
    volumes:
      - ollama:/root/.ollama
```

#### Security Options
```yaml
services:
  ollama:
    image: ollama/ollama
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```

### Resource Limits

```yaml
services:
  ollama:
    image: ollama/ollama
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 16G
        reservations:
          memory: 8G
```

---

## Compliance Considerations

### GDPR

- **Data Minimization**: Only process necessary data
- **Right to Erasure**: Clear conversation history
- **Data Portability**: Export in standard formats

```python
# Clear all user data
import shutil
shutil.rmtree("./user_data")

# Export conversations
import json
with open("export.json", "w") as f:
    json.dump(conversations, f)
```

### HIPAA

For healthcare data:

- Use encrypted storage
- Enable audit logging
- Restrict access controls
- Air-gap if possible

```python
# Audit logging
import logging
from datetime import datetime

logging.basicConfig(
    filename='audit.log',
    level=logging.INFO,
    format='%(asctime)s - %(message)s'
)

def audit_log(user, action, data_type):
    logging.info(f"USER:{user} ACTION:{action} DATA:{data_type}")
```

### SOC 2

- Document security policies
- Implement access controls
- Regular security reviews
- Incident response plan

---

## Security Checklist

### Initial Setup

- [ ] Install from official sources only
- [ ] Verify checksums/signatures
- [ ] Set restrictive file permissions
- [ ] Enable firewall
- [ ] Bind to localhost only

### Network Security

- [ ] Block external access by default
- [ ] Use reverse proxy with auth if exposing
- [ ] Enable TLS for network access
- [ ] Implement rate limiting
- [ ] Monitor network traffic

### Data Protection

- [ ] Encrypt disk storage
- [ ] Secure model directory permissions
- [ ] Clear sensitive data from memory
- [ ] Manage logs securely
- [ ] Regular backups (encrypted)

### Container Security

- [ ] Use official images
- [ ] Run as non-root
- [ ] Set resource limits
- [ ] Enable security options
- [ ] Regular image updates

### Operational Security

- [ ] Regular security updates
- [ ] Monitor for vulnerabilities
- [ ] Audit access logs
- [ ] Incident response plan
- [ ] Security documentation

---

## Common Security Mistakes

### Don't Do This

```bash
# Exposing to all interfaces
ollama serve --host 0.0.0.0  # BAD - accessible from network

# Running as root
sudo ollama serve  # BAD - unnecessary privileges

# Disabling security
docker run --privileged ollama/ollama  # BAD - excessive permissions
```

### Do This Instead

```bash
# Localhost only
ollama serve  # GOOD - default localhost

# Non-root
ollama serve  # GOOD - normal user

# Minimal permissions
docker run --security-opt no-new-privileges ollama/ollama  # GOOD
```

---

## Monitoring and Alerting

### Basic Monitoring

```bash
# Monitor Ollama process
watch -n 5 'ps aux | grep ollama'

# Check port status
ss -tlnp | grep 11434

# Monitor resource usage
htop -p $(pgrep ollama)
```

### Security Monitoring

```python
# Simple security monitor
import subprocess
import time
from datetime import datetime

def check_security():
    # Check open ports
    ports = subprocess.run(
        ['ss', '-tlnp'],
        capture_output=True, text=True
    )

    if '0.0.0.0:11434' in ports.stdout:
        alert("WARNING: Ollama exposed to all interfaces!")

    # Check connections
    connections = subprocess.run(
        ['ss', '-tn', 'state', 'established'],
        capture_output=True, text=True
    )

    # Log unusual connections
    for line in connections.stdout.split('\n'):
        if '11434' in line and '127.0.0.1' not in line:
            alert(f"External connection: {line}")

def alert(message):
    timestamp = datetime.now().isoformat()
    print(f"[{timestamp}] SECURITY: {message}")
    # Add email/Slack notification here

while True:
    check_security()
    time.sleep(60)
```

---

[Back to Main README](../README.md)
