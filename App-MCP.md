## 🤖 AI MCP Interactions

**AI MCP (Model Context Protocol)** is an interface for interacting with Kozen and its modules through JSON-based communication protocols.

### Example of AI MCP Configuration

Below is an interaction example using AI MCP, including server setups and environment configurations:

```json
{
  "servers": {
    "kozen": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@mongodb-solution-assurance/kozen@latest", "--type=mcp"],
      "env": {
        "MDB_URI": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",
        "MDB_MASTER_KEY": "iHcjopV685wCgFr13iqLcJVtptutaSDPHi4Z",
        "ATLAS_PROJECT_ID": "atIzyuAxXXCk",
        "ATLAS_PRIVATE_KEY": "7icW59e",
        "ATLAS_PUBLIC_KEY": "kkr4zW6",
        "PULUMI_CONFIG_PASSPHRASE": "demo",
        "KOZEN_LOG_LEVEL": "NONE"
      }
    }
  },
  "inputs": []
}
```

---

← Previous: [Application CLI](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-CLI) | Next: [Assistant](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Assistant) →