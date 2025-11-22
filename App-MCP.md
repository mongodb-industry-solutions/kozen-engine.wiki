# 🤖 Integrating Kozen with LLMs and SLMs via MCP

## 🌟 Introduction to MCP

**MCP** stands for **Model Context Protocol**, a JSON-based communication protocol designed to enable integration between task execution frameworks like Kozen and advanced systems such as **Large Language Models (LLMs)** or **Small Language Models (SLMs)**.

MCP provides a structured way to interact with Kozen and its modules through external tools, making it possible to leverage Kozen's capabilities in workflows where traditional CLI tools may not be enough.

### 🎯 Key Advantages of MCP for Kozen Users:

- **Ease of Integration**: MCP creates a standardized communication protocol that seamlessly interfaces Kozen with AI models, external systems, and automation pipelines.
- **Modular Functionality**: Tasks can be triggered and handled dynamically, similar to CLI but using JSON and protocol-driven commands.
- **Versatility**: Supports advanced runtime types (`--type=mcp`) for non-CLI environments, such as **VS Code** integrations, SLM-driven workflows, and more.

---

## 🔧 Requirements for Using MCP

### 📦 Module Installation

To use MCP with Kozen successfully, **ensure that required modules** are installed locally or globally via npm. Unlike CLI, where default modules may load automatically, MCP requires explicit module loading.

1️⃣ **Installing Modules:**
_Install modules locally for your project:_

```bash
npm install @kozen/trigger @kozen/template
```

_Alternatively, install them globally for broader usage:_

```bash
npm install -g @kozen/engine @kozen/trigger
```

If modules are not installed or incompatible with the Kozen engine, MCP interactions may fail, as the modules’ services won’t be exposed within the protocol.

---

### ⚠️ Important Note: Module Compatibility

Not all Kozen modules support MCP out of the box. When using MCP-based workflows, ensure that the modules you configure explicitly expose their functionalities via MCP. Modules that do not support MCP will not make their services or features available in this interface.

---

## 🚀 Defining Interactions via MCP

Similar to the CLI interface, users must:

1. **Specify the modules to load explicitly** using `--moduleLoad`.
2. **Set the interaction type** using `--type=mcp` (default interaction type is CLI; hence it must be defined explicitly for MCP).

### JSON Configuration Example

Below are examples of JSON configurations modeled after the standard used in **VS Code extensions**, showing how MCP interactions can be defined and customized.

---

### ✅ Example 1: Using `ts-node`

This configuration runs Kozen using `ts-node` and sets the interaction type to MCP:

```json
{
  "servers": {
    "kozen": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "ts-node", "bin/kozen.ts", "--type=mcp"],
      "env": {
        "MDB_URI": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",
        "MDB_MASTER_KEY": "<MDB_MASTER_KEY>",
        "ATLAS_PROJECT_ID": "<ATLAS_PROJECT_ID>",
        "ATLAS_PRIVATE_KEY": "<ATLAS_PRIVATE_KEY>",
        "ATLAS_PUBLIC_KEY": "<ATLAS_PUBLIC_KEY>",
        "PULUMI_CONFIG_PASSPHRASE": "<PULUMI_CONFIG_PASSPHRASE>",
        "KOZEN_LOG_LEVEL": "NONE",
        "KOZEN_MODULE_LOAD": "@kozen/template,@kozen/trigger"
      }
    }
  },
  "inputs": []
}
```

---

### ✅ Example 2: Standard with Preinstalled Module

This configuration assumes Kozen and its modules are **pre-installed** globally using npm:

```json
{
  "servers": {
    "kozen": {
      "type": "stdio",
      "command": "npx",
      "args": ["kozen"],
      "env": {
        "MDB_URI": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",
        "MDB_MASTER_KEY": "<master_key>",
        "ATLAS_PROJECT_ID": "<project_id>",
        "ATLAS_PRIVATE_KEY": "<private_key>",
        "ATLAS_PUBLIC_KEY": "<public_key>",
        "KOZEN_CONFIG": "kozen.js.json",
        "KOZEN_LOG_LEVEL": "NONE",
        "KOZEN_APP_TYPE": "mcp",
        "KOZEN_MODULE_LOAD": "@kozen/template,@kozen/trigger,@kozen/iam-rectification"
      }
    }
  },
  "inputs": []
}
```

---

## 🖥️ Using the `--type` Parameter

When integrating Kozen within MCP workflows, the type of application interface used must be defined explicitly:

- The `--type` parameter determines how the Kozen engine interprets commands and executes modules.
- **Default Value:** If not specified, the `--type` defaults to **CLI**.
- **To enable MCP:** Add `--type=mcp`, ensuring communication protocols are correctly triggered.

---

## 🛠️ Working with Environment Variables

As in CLI workflows, MCP uses **environment variables** to configure runtime interactions comprehensively. Define these global variables within the JSON configuration or manage them locally for specific workflows:

### Core Variables for MCP Configuration

| Variable            | Description                                              | Default Value     |
| ------------------- | -------------------------------------------------------- | ----------------- |
| `MDB_URI`           | MongoDB connection string used in Kozen modules.         | None              |
| `MDB_MASTER_KEY`    | Master key for secure authentication.                    | None              |
| `ATLAS_PROJECT_ID`  | MongoDB Atlas project identifier.                        | None              |
| `ATLAS_PRIVATE_KEY` | Private key for Atlas API authentication.                | None              |
| `ATLAS_PUBLIC_KEY`  | Public key for Atlas API authentication.                 | None              |
| `KOZEN_CONFIG`      | Path to JSON configuration file for `kozen`.             | `cfg/config.json` |
| `KOZEN_MODULE_LOAD` | List of modules to load explicitly, separated by commas. | None              |
| `KOZEN_APP_TYPE`    | Defines application interaction type (e.g., CLI, MCP).   | `cli`             |

---

## 📝 Practical Workflow Examples

### 1️⃣ Using MCP Interaction with Trigger and Template Modules

#### JSON Configuration Example:

```json
{
  "servers": {
    "kozen": {
      "type": "stdio",
      "command": "npx",
      "args": ["kozen"],
      "env": {
        "KOZEN_MODULE_LOAD": "@kozen/template,@kozen/trigger",
        "MDB_URI": "mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>",
        "KOZEN_APP_TYPE": "mcp",
        "KOZEN_LOG_LEVEL": "DEBUG"
      }
    }
  },
  "inputs": []
}
```

This configuration enables debugging logs and integrates both the **trigger** and **template** modules, targeting a MongoDB instance running locally.

---

### 2️⃣ Flexible Configuration Using `.env` Files

For development workflows, use local `.env` files instead of embedding sensitive configurations in JSON.

#### Example `.env` file:

```env
MDB_URI=mongodb+srv://<user>:<pass>@<cluster>/<database>
KOZEN_MODULE_LOAD=@kozen/template,@kozen/trigger
KOZEN_APP_TYPE=mcp
```

Use the `.env` file for configurations and ensure your MCP integration respects modular dependencies.

---

## 🚀 Why Use MCP for Kozen Integration?

- Provides **protocol-driven workflows**, perfect for environments relying on standardized JSON communication.
- Supports **modular task execution**, making it easier to integrate Kozen's functionalities into advanced runtimes like VS Code extensions, custom automation engines, or AI pipelines.
- Simplifies **environment management** through explicit configuration and flexible variable handling.

---

## 📚 References

- [Kozen Engine Wiki](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)
- [Trigger Module Documentation](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki)

---

← Previous: [Application CLI](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-CLI) | Next: [Assistant](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Assistant) →
