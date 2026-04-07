# RTK-MCP Bridge

An MCP (Model Context Protocol) server that acts as a filter layer between your shell and LLMs. It wraps shell commands with `rtk` (Rust Token Killer) to compress output, saving tokens and improving efficiency.

## Prerequisite
- Python 3.10+
- `rtk` CLI tool installed in your system.

## Installation
1. Create a virtual environment:
   ```bash
   python3 -m venv venv
   ```
2. Install dependencies:
   ```bash
   ./venv/bin/pip install -r requirements.txt
   ```

## Usage
Run the server using Python or directly:
```bash
./venv/bin/python3 rtk-cli-server
# OR
./rtk-cli-server
```

### Config for MCP Clients (e.g. Claude Desktop)
Add the following to your MCP config:
```json
{
  "mcpServers": {
    "rtk-bridge": {
      "command": "/path/to/rtk-mcp-bridge/venv/bin/python3",
      "args": ["/path/to/rtk-mcp-bridge/rtk-cli-server"]
    }
  }
}
```

## Tools
- `execute_rtk_command(command)`: Executes the given shell command wrapped with `rtk` and returns the compressed output.
