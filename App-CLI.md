## 🖥️ CLI Interactions

Below are examples of how to interact with **Kozen** through its **CLI interface**:

### General Help Command

```bash
npx kozen --action=help
```

### Run the `list` method from the `template` module/tool

```bash
npx kozen --action=template:list
```

### Create the environment file: `/home/user/.env`

```
MDB_URI=mongodb+srv://<user>:<pass>@<cluster>/<database>?retryWrites=true&w=majority&appName=<app>
MDB_MASTER_KEY=iHcjopV685wCgFr13iqLcJVtptutaSDPHi4Z
ATLAS_PROJECT_ID=atIzyuAxXXCk
ATLAS_PRIVATE_KEY=7icW59e
ATLAS_PUBLIC_KEY=kkr4zW6
PULUMI_CONFIG_PASSPHRASE=demo
KOZEN_LOG_LEVEL=NONE
```

### Run the `list` method from the `template` module/tool with a static environment file

```bash
npx kozen --action=template:list --envFile=/home/user/.env
```

---

← Previous: [Modules](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Modules) | Next: [Application MCP](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-MCP) →