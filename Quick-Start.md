# Quick Start Guide

This guide provides a step-by-step setup process for deploying codex-litellm with a LiteLLM backend. The workflow requires first establishing a LiteLLM endpoint, then installing and configuring the codex-litellm client.

## Prerequisites

Before beginning, ensure you have:
- Access to at least one LLM provider API key
- Command line access

**Note**: This project is written in Rust and uses npm for binary distribution. No Node.js development environment is required.

## Step 1: LiteLLM Backend Setup

### Option A: LiteLLM Cloud Service (Recommended for Production)

Set up LiteLLM Cloud or use a managed service and obtain your endpoint URL and API key.

### Option B: Self-Hosted LiteLLM Server

#### Docker Deployment
```bash
# Create LiteLLM configuration
cat > litellm-config.yaml << 'EOF'
model_list:
  - model_name: "gpt-4"
    litellm_params:
      model: "openai/gpt-4"
      api_key: "your-openai-api-key"

litellm_settings:
  drop_params: ["stream", "tools", "tool_choice"]
EOF

# Deploy LiteLLM with Docker
docker run -d -p 4000:4000 \
  -v $(pwd)/litellm-config.yaml:/app/config.yaml \
  --name litellm-server \
  litellm/litellm:latest \
  --config /app/config.yaml --port 4000

# Verify LiteLLM is running
curl http://localhost:4000/v1/models
```

#### Python Installation
```bash
# Install LiteLLM
pip install litellm

# Create configuration file
cat > litellm-config.yaml << 'EOF'
model_list:
  - model_name: "gpt-4"
    litellm_params:
      model: "openai/gpt-4"
      api_key: "your-openai-api-key"
EOF

# Start LiteLLM server
litellm --config litellm-config.yaml --port 4000
```

## Step 2: codex-litellm Installation

### Platform-Specific Installation

#### macOS, Linux, and Windows
```bash
# Install via npm (binary distribution)
npm install -g @avikalpa/codex-litellm

# Verify installation
codex-litellm --version

# Optional: Create convenient alias
echo 'alias cdxl="codex-litellm"' >> ~/.bashrc
# Optional: For complete separation from upstream codex config:
echo 'alias cdxl="CODEX_HOME=~/.codex-litellm codex-litellm"' >> ~/.bashrc
source ~/.bashrc
```

#### Termux (Android)
```bash
# Update package manager
pkg update && pkg upgrade

# Install codex-litellm
npm install -g @avikalpa/codex-litellm

# Verify installation
codex-litellm --version

# Optional: Create convenient alias
echo 'alias cdxl="codex-litellm"' >> ~/.bashrc
# Optional: For complete separation from upstream codex config:
echo 'alias cdxl="CODEX_HOME=~/.codex-litellm codex-litellm"' >> ~/.bashrc
source ~/.bashrc
```

#### OpenWrt
```bash
# Update package manager
opkg update

# Install codex-litellm
npm install -g @avikalpa/codex-litellm

# Verify installation
codex-litellm --version

# Optional: Create convenient alias
echo 'alias cdxl="codex-litellm"' >> ~/.profile
echo 'alias cdxl="CODEX_HOME=~/.codex-litellm codex-litellm"' >> ~/.profile
source ~/.profile
```

## Step 3: Environment Configuration

Configure codex-litellm to connect to your LiteLLM backend:

```bash
# Set LiteLLM connection parameters
export LITELLM_API_KEY="your-litellm-api-key"
export LITELLM_BASE_URL="http://localhost:4000"  # Use your LiteLLM endpoint

# Optional: Configure workspace location
export CODEX_HOME="$HOME/.codex-litellm"
```

## Step 4: Initial Configuration

Create the initial configuration file:

```bash
# Create configuration directory
mkdir -p $CODEX_HOME

# Create basic configuration
cat > $CODEX_HOME/config.toml << 'EOF'
[general]
model_provider = "litellm"
api_base = "http://localhost:4000"

[litellm]
api_key = "your-litellm-api-key"
EOF
```

## Step 5: Verification and Testing

### Test Basic Functionality
```bash
# Test simple query (or use alias: cdxl exec "...")
codex-litellm exec "What is the capital of France?"

# Test code generation
codex-litellm exec "Write a Python function to calculate factorial"
```

### Test Advanced Features
```bash
# Test tool usage
codex-litellm exec "List files in current directory and show their sizes"

# Test interactive mode
codex-litellm
```

After setting up the alias, you can use `cdxl` instead of `codex-litellm` in all commands.

**Note**: The `CODEX_HOME` override alias is optional - use it only if you want complete separation of configuration data between this fork and the upstream OpenAI Codex CLI.

## Troubleshooting

### Common Issues

#### Connection Errors
```bash
# Verify LiteLLM server accessibility
curl -H "Authorization: Bearer $LITELLM_API_KEY" \
     "$LITELLM_BASE_URL/v1/models"

# Check network connectivity
ping -c 3 $(echo $LITELLM_BASE_URL | sed 's|https\?://||' | cut -d: -f1)
```

#### Installation Problems
```bash
# Clear npm cache
npm cache clean --force

# Reinstall globally
npm uninstall -g @avikalpa/codex-litellm
npm install -g @avikalpa/codex-litellm
```

#### Configuration Issues
```bash
# Verify configuration syntax
codex-litellm --help

# Check environment variables
env | grep LITELLM
env | grep CODEX
```

### Platform-Specific Solutions

#### Termux Issues
```bash
# Fix storage permissions if needed
termux-setup-storage

# Resolve package conflicts
pkg install clang python make
```

#### OpenWrt Issues
```bash
# Increase npm timeout for slow networks
npm config set timeout 60000

# Use alternative npm registry if needed
npm config set registry https://registry.npmjs.org/
```

## Next Steps

After successful setup:

1. **Explore Configuration Options**: Review the [LiteLLM Configuration Guide](./An-Example-of-LiteLLM-Configuration)
2. **Deploy in Production**: Follow the [Production Deployment Patterns](./Production-Patterns)
3. **Set Up Monitoring**: Implement the [Monitoring & Observability Guide](./Monitoring-Guide)
4. **Review Documentation**: Complete documentation is available in the [Project Wiki](https://github.com/avikalpa/codex-litellm/wiki)

## License Information

This project is licensed under the MIT License. The upstream OpenAI Codex project uses the Apache License. Please ensure compliance with both licenses when deploying or modifying the software.

## Support

- **Documentation**: [Project Wiki](https://github.com/avikalpa/codex-litellm/wiki)
- **Issues**: [GitHub Issues](https://github.com/avikalpa/codex-litellm/issues)
- **Configuration**: [LiteLLM Documentation](https://docs.litellm.ai/)

---

**Expected Setup Time**: 10-15 minutes depending on platform and network speed.

**Minimum Requirements**: Command line access, internet connection, LLM provider API access.