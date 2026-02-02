# how to build and config local Claude connect to this MCP server

```
uv init
uv venv
source venv/usr/bin/activate

uv add openai mcp[cli]

uv build
uv run --no-editable chess


## claude config
{
    "mcpServers": {
      "chess": {
        "command": "/opt/homebrew/bin/uvx",
        "args": ["--from", "/Users/xc/Desktop/MLE/mcp-chess", "mcp-chess"]
      }
    }
  }
```# mcp-chess
