# Milvus Local - Self-Hosted Vector Database for AI Coding Assistants

A Docker-based local Milvus setup optimized for semantic code search with AI coding assistants like Claude Code, Cursor, Windsurf, and other MCP-compatible IDEs.

## What is This?

This setup provides a **local vector database** for storing code embeddings, enabling semantic code search without relying on cloud services. Your code stays on your machine.

### Architecture

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Your Codebase  │────▶│  OpenAI API  │────▶│  Local Milvus   │
│                 │     │ (Embeddings) │     │  (Vector Store) │
└─────────────────┘     └──────────────┘     └─────────────────┘
         │                                            │
         │         ┌──────────────────────┐          │
         └────────▶│  claude-context-mcp  │◀─────────┘
                   │    (MCP Server)      │
                   └──────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              ▼             ▼             ▼
        Claude Code      Cursor      Windsurf
```

## Prerequisites

- **Docker Desktop** installed and running
- **Node.js** 18+ (for npx)
- **OpenAI API Key** (for embeddings - very cheap ~$0.02/1M tokens)

## Quick Start

### 1. Start Milvus

```bash
cd milvus-local
docker-compose up -d
```

Wait ~60 seconds for Milvus to initialize. Verify it's running:

```bash
curl http://localhost:9091/healthz
# Should return: OK
```

### 2. Configure Your IDE

#### Claude Code

Add to your project's MCP config (or use `claude mcp add`):

```json
{
  "mcpServers": {
    "claude-context": {
      "type": "stdio",
      "command": "npx",
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "sk-proj-your-key-here",
        "MILVUS_ADDRESS": "127.0.0.1:19530",
        "MILVUS_TOKEN": "local"
      }
    }
  }
}
```

Or run:
```bash
claude mcp add claude-context \
  --env OPENAI_API_KEY=sk-proj-xxx \
  --env MILVUS_ADDRESS=127.0.0.1:19530 \
  --env MILVUS_TOKEN=local \
  -- npx @zilliz/claude-context-mcp@latest
```

#### Cursor

Add to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "claude-context": {
      "command": "npx",
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "sk-proj-your-key-here",
        "MILVUS_ADDRESS": "127.0.0.1:19530",
        "MILVUS_TOKEN": "local"
      }
    }
  }
}
```

#### Windsurf / Codeium

Add to your MCP configuration file:

```json
{
  "mcpServers": {
    "claude-context": {
      "command": "npx",
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "sk-proj-your-key-here",
        "MILVUS_ADDRESS": "127.0.0.1:19530",
        "MILVUS_TOKEN": "local"
      }
    }
  }
}
```

#### VS Code with Continue

Add to `.continue/config.json`:

```json
{
  "experimental": {
    "mcpServers": {
      "claude-context": {
        "command": "npx",
        "args": ["@zilliz/claude-context-mcp@latest"],
        "env": {
          "OPENAI_API_KEY": "sk-proj-your-key-here",
          "MILVUS_ADDRESS": "127.0.0.1:19530",
          "MILVUS_TOKEN": "local"
        }
      }
    }
  }
}
```

### 3. Index Your Codebase

Once configured, use the MCP tools to index:

```
index_codebase /path/to/your/project
```

Or in Claude Code, the tools are available as:
- `mcp__claude-context__index_codebase`
- `mcp__claude-context__search_code`
- `mcp__claude-context__get_indexing_status`

## Configuration Options

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MILVUS_ADDRESS` | Milvus server address | `127.0.0.1:19530` |
| `MILVUS_TOKEN` | Authentication token | `local` (no auth) |
| `OPENAI_API_KEY` | OpenAI API key for embeddings | Required |
| `EMBEDDING_MODEL` | OpenAI embedding model | `text-embedding-3-small` |

### Embedding Model Options

| Model | Cost | Dimensions | Recommendation |
|-------|------|------------|----------------|
| `text-embedding-3-small` | $0.02/1M tokens | 1536 | Best value |
| `text-embedding-3-large` | $0.13/1M tokens | 3072 | Higher quality |
| `text-embedding-ada-002` | $0.10/1M tokens | 1536 | Legacy |

## Docker Commands

```bash
# Start Milvus
docker-compose up -d

# Stop Milvus
docker-compose down

# View logs
docker logs milvus

# Check status
docker ps --filter "name=milvus"

# Reset (delete all data)
docker-compose down -v
docker-compose up -d
```

## Troubleshooting

### Milvus won't start / keeps restarting

**Error**: `embedded etcd can not be used under distributed mode`

**Fix**: Ensure `DEPLOY_MODE: "STANDALONE"` is set in docker-compose.yml (already configured in this repo).

### Connection refused on port 19530

**Fix**: Wait ~60 seconds after starting Milvus. Check health:
```bash
curl http://localhost:9091/healthz
```

### MCP server not connecting

1. Ensure Milvus is running: `docker ps`
2. Check your IDE's MCP configuration syntax
3. Verify OpenAI API key is valid
4. Restart your IDE after config changes

### Indexing fails

- Check available disk space
- Verify OpenAI API key has credits
- Try with a smaller subdirectory first

## Cost Estimation

For a typical codebase:

| Codebase Size | Files | Estimated Cost |
|---------------|-------|----------------|
| Small (10K LOC) | ~100 | ~$0.01 |
| Medium (100K LOC) | ~500 | ~$0.05 |
| Large (1M LOC) | ~5000 | ~$0.50 |

*Costs are one-time for initial indexing. Incremental updates are even cheaper.*

## Fully Offline Mode (Optional)

For complete offline operation, you can use Ollama for embeddings:

```json
{
  "env": {
    "EMBEDDING_PROVIDER": "Ollama",
    "OLLAMA_HOST": "http://127.0.0.1:11434",
    "MILVUS_ADDRESS": "127.0.0.1:19530",
    "MILVUS_TOKEN": "local"
  }
}
```

This requires running Ollama with an embedding model like `nomic-embed-text`.

## License

MIT

## Credits

- [Milvus](https://milvus.io/) - Open-source vector database
- [@zilliz/claude-context-mcp](https://github.com/zilliztech/claude-context) - MCP server for semantic code search
- [Model Context Protocol](https://modelcontextprotocol.io/) - Protocol for AI tool integration
