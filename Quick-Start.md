# Quick Start Guide

Get codex-litellm running in under 5 minutes on any platform. This guide covers the fastest path from zero to working CLI with LiteLLM backend.

## 🚀 TL;DR - One Command Setup

```bash
# Install and run in one command
npx @avikalpa/codex-litellm exec "hello world"
```

That's it! The CLI will guide you through LiteLLM setup automatically.

## 📋 Platform-Specific Installation

### macOS / Linux / Windows

#### Option 1: NPM (Recommended)
```bash
# Global installation
npm install -g @avikalpa/codex-litellm

# Test installation
codex-litellm exec "What is 2+2?"
```

#### Option 2: NPX (No installation)
```bash
# Run directly without installing
npx @avikalpa/codex-litellm exec "hello world"
```

### Termux (Android)

```bash
# Update packages
pkg update && pkg upgrade

# Install required dependencies
pkg install nodejs npm git

# Install codex-litellm
npm install -g @avikalpa/codex-litellm

# Test installation
codex-litellm exec "test from termux"
```

### OpenWrt

```bash
# Install Node.js if not present
opkg update
opkg install node node-npm

# Install codex-litellm
npm install -g @avikalpa/codex-litellm

# Test installation
codex-litellm exec "test from openwrt"
```

## ⚙️ LiteLLM Backend Setup

### Option 1: Use Vercel AI Gateway (Easiest)

```bash
# Set your Vercel AI Gateway key
export LITELLM_API_KEY="sk-vercel-..."
export LITELLM_BASE_URL="https://gateway.vercel.ai"

# Test the setup
codex-litellm exec "test with vercel gateway"
```

### Option 2: Quick LiteLLM Docker Setup

```bash
# Create quick litellm config
cat > litellm-config.yaml << 'EOF'
model_list:
  - model_name: "gpt-4"
    litellm_params:
      model: "openai/gpt-4"
      api_key: "your-openai-key"

litellm_settings:
  drop_params: ["stream", "tools", "tool_choice"]  # Basic compatibility
EOF

# Start LiteLLM proxy
docker run -p 4000:4000 \
  -v $(pwd)/litellm-config.yaml:/app/config.yaml \
  litellm/litellm:latest \
  --config /app/config.yaml --port 4000

# In another terminal, set environment
export LITELLM_API_KEY="your-key"
export LITELLM_BASE_URL="http://localhost:4000"

# Test with local proxy
codex-litellm exec "test with local litellm"
```

### Option 3: Quick Python LiteLLM Server

```bash
# Install LiteLLM
pip install litellm

# Create quick server
cat > quick_litellm.py << 'EOF'
from litellm import completion
from fastapi import FastAPI
from pydantic import BaseModel
import uvicorn

app = FastAPI()

class ChatRequest(BaseModel):
    model: str
    messages: list
    temperature: float = 0.7

@app.post("/v1/chat/completions")
async def chat_completions(request: ChatRequest):
    response = completion(
        model=request.model,
        messages=request.messages,
        temperature=request.temperature
    )
    return response

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=4000)
EOF

# Start the server
python quick_litellm.py &

# Set environment variables
export LITELLM_API_KEY="your-openai-key"  # or other provider key
export LITELLM_BASE_URL="http://localhost:4000"

# Test
codex-litellm exec "test with python litellm"
```

## 🔧 Environment Variables

### Required Variables

```bash
# Set these before running codex-litellm
export LITELLM_API_KEY="your-api-key"
export LITELLM_BASE_URL="your-litellm-endpoint"
```

### Optional Variables

```bash
# Custom workspace (default: ~/.codex-litellm)
export CODEX_HOME="/path/to/your/workspace"

# Enable debug logging
export RUST_LOG="debug"

# Context window size (default: 130000)
export CODEX_CONTEXT_LENGTH="130000"
```

## 🧪 Quick Test Suite

### Test 1: Basic Chat
```bash
codex-litellm exec "What is the capital of France?"
```

### Test 2: Code Generation
```bash
codex-litellm exec "Write a Python function to calculate factorial"
```

### Test 3: Tool Usage
```bash
codex-litellm exec "List files in current directory and show sizes"
```

### Test 4: Interactive Mode
```bash
codex-litellm chat
# Then type your messages interactively
```

## 🔍 Troubleshooting

### "No assistant message" Error
```bash
# Check LiteLLM connection
curl -H "Authorization: Bearer $LITELLM_API_KEY" \
     "$LITELLM_BASE_URL/v1/models"

# Common fixes:
# 1. Verify API key is correct
# 2. Check LiteLLM server is running
# 3. Ensure network connectivity
```

### Installation Issues
```bash
# Clear npm cache
npm cache clean --force

# Reinstall
npm uninstall -g @avikalpa/codex-litellm
npm install -g @avikalpa/codex-litellm
```

### Termux Specific Issues
```bash
# Fix storage permissions (if needed)
termux-setup-storage

# Update to latest packages
pkg update && pkg upgrade
```

### OpenWrt Specific Issues
```bash
# Increase npm timeout if slow network
npm config set timeout 60000

# Install from specific registry if needed
npm config set registry https://registry.npmjs.org/
```

## 🎯 Next Steps

Once you have codex-litellm running:

1. **Explore Features**: Try `/model` to switch between different LiteLLM models
2. **Check Status**: Use `/status` to see usage statistics and configuration
3. **Configure Caching**: Set up Redis for better performance (see Configuration Guide)
4. **Production Setup**: Deploy with Docker/Kubernetes (see Production Patterns)

## 📚 Advanced Configuration

For production use and advanced features, see:
- [LiteLLM Configuration Guide](./An-Example-of-LiteLLM-Configuration)
- [Production Deployment Patterns](./Production-Patterns)
- [Monitoring & Observability](./Monitoring-Guide)

## 🆘 Get Help

- **Issues**: [GitHub Issues](https://github.com/avikalpa/codex-litellm/issues)
- **Documentation**: [Project Wiki](https://github.com/avikalpa/codex-litellm/wiki)
- **Troubleshooting**: [FAQ](./Troubleshooting-FAQ)

---

**Expected Setup Time**: 2-5 minutes depending on platform and network speed.

**Minimum Requirements**: Node.js 18+, internet connection, LiteLLM API access.