## 🖥️ A Powerful Interface to Control Kozen Ecosystem

The Kozen CLI provides an intuitive and efficient way to interact with the framework and its modules. Whether you use modules for managing MongoDB triggers, templates, secrets, or IAM rectifications, the CLI ensures seamless and customizable integration options.

---

## 🚀 Features of Kozen CLI

- Delivers a user-friendly interface for task execution across various modules.
- Always displays a diagnostic banner containing essential metadata:
  - **Engine information**: Name, version, license, and link to documentation.
  - **Module details**: Name, package origin, module version, and direct link to module wiki (appears when module documentation is loaded).
- Streamlines workflows for development and deployment through **modular loading** and **customizable environments**.

### 🔖 Example of Header Banner:

When you invoke the CLI, the header banner provides clarity about the loaded components.

```text
#    ##....##..#######..########.########.##....##
#    ##...##..##.....##......##..##.......###...##
#    ##..##...##.....##.....##...##.......####..##
#    #####....##.....##....##....######...##.##.##
#    ##..##...##.....##...##.....##.......##..####
#    ##...##..##.....##..##......##.......##...###
#    ##....##..#######..########.########.##....##
#
#    Engine: Task Execution Framework
#    Version: 1.1.13
#    License: MIT
#    Homepage: https://github.com/mongodb-industry-solutions/kozen-engine/wiki
...............................................................................
#    Module: 'trigger' from '@kozen/trigger' package
#    Version: 1.0.5
#    Wiki: https://github.com/mongodb-industry-solutions/kozen-trigger/wiki
#
```

This header helps developers identify loaded versions and compatibility issues with modules, ensuring smoother debugging and troubleshooting.

---

## 📥 Installation Options

### Using Node.js

Kozen CLI can be installed and run in **global**, **local**, or **on-demand** contexts:

1. **Global Installation**:  
   Allows you to run Kozen commands from any directory.

   ```bash
   npm install -g @kozen/engine
   kozen --action=help
   ```

2. **Local Project Installation**:  
   Ensures specific versions of Kozen are pinned to a project directory, useful for isolated workflows.

   ```bash
   npm install @kozen/engine
   npx kozen --action=help
   ```

3. **One-off Execution with npx**:  
   Perfect for quick diagnostics or single-use commands without installing Kozen globally.
   ```bash
   npx kozen --action=help
   ```

### Alternative Platforms

Kozen is also compatible with **Bun** and **Deno**, providing flexibility for JS runtimes.

1. **Bun**:

   ```bash
   bun add -g @kozen/engine
   bunx kozen --action=help
   ```

2. **Deno**:
   ```bash
   deno run --allow-env --allow-read --allow-net npm:@kozen/engine --action=help
   ```

For a better understanding of the support for JavaScript/TypeScript runtime environments, refer to the [Installation section](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Get-Started).

---

## 📦 Loading Kozen Modules

Kozen offers a modular architecture to keep its core lightweight. You must explicitly define which modules to load during runtime, otherwise they won't be bootstrapped and their functionalities will remain unavailable.

### 1️⃣ Loading Modules via CLI Argument

Kozen allows you to specify modules in the command using the `--moduleLoad` option:

```bash
npx kozen --moduleLoad=@kozen/trigger,@kozen/template --action=trigger:help
```

Here, both the **trigger** and **template** modules are loaded into the environment for the specific action (`trigger:help`).

---

### 2️⃣ Loading Modules via Environment Variable

To simplify workflows and avoid repeatedly specifying `--moduleLoad`, you can define modules globally using the `KOZEN_MODULE_LOAD` environment variable:

#### Example (Linux/macOS):

```bash
export KOZEN_MODULE_LOAD=@kozen/template,@kozen/trigger
npx kozen --action=trigger:help
```

#### Example (Windows - PowerShell):

```powershell
$Env:KOZEN_MODULE_LOAD = '@kozen/template,@kozen/trigger'
npx kozen --action=trigger:help
```

#### Example (Windows - Command Prompt):

```cmd
set KOZEN_MODULE_LOAD=@kozen/template,@kozen/trigger
npx kozen --action=trigger:help
```

---

### 3️⃣ Loading Modules from `.env` Files

Local `.env` files provide a convenient way to set module configurations without permanently altering system-wide variables.

#### Example `.env` file:

```env
KOZEN_MODULE_LOAD=@kozen/template,@kozen/trigger,@kozen/iam-rectification
KOZEN_STACK=dev
KOZEN_CONFIG=./cfg/config.dev.json
```

Save this file as `.env` in your project directory, then run Kozen:

```bash
npx kozen --action=trigger:help
```

If you have multiple `.env` files (e.g., `.env.prod`, `.env.staging`), you can specify the desired file using:

```bash
npx kozen --action=trigger:help --envFile=./local.env
```

---

## 🛠️ Examples

### 🔧 Define Environment Variables

#### Linux Example:

```bash
export KOZEN_MODULE_LOAD=@kozen/iam-rectification,@kozen/template,@kozen/trigger
export KOZEN_STACK=dev
export KOZEN_CONFIG=./cfg/config.dev.json
```

#### Windows Example: (PowerShell)

```powershell
$Env:KOZEN_MODULE_LOAD = '@kozen/iam-rectification,@kozen/template,@kozen/trigger'
$Env:KOZEN_STACK = 'dev'
$Env:KOZEN_CONFIG = '.\\cfg\\config.dev.json'
```

---

## 📝 Practical Workflows

1️⃣ **List Available Template Components**:

```bash
npx kozen --moduleLoad=@kozen/template --action=template:list
```

2️⃣ **Trigger Help via Environment Variable Loading**:

```bash
export KOZEN_MODULE_LOAD=@kozen/trigger
npx kozen --action=trigger:help
```

3️⃣ **Load and Execute Multiple Modules**:

```bash
npx kozen --moduleLoad=@kozen/trigger,@kozen/template,@kozen/iam-rectification --action=trigger:start
```

---

## 🌐 Core CLI Options

| Option                       | Description                                      | Default Value     |
| ---------------------------- | ------------------------------------------------ | ----------------- |
| `--action=<[module:]action>` | Specifies the task to execute (`help`, `start`). | **Required**      |
| `--module=<controller>`      | Shortcut to set active controller manually.      | None              |
| `--moduleLoad=<pkg[,pkg]>`   | Comma-separated list of modules to load.         | None              |
| `--config=<path>`            | JSON configuration file.                         | `cfg/config.json` |
| `--stack=<environment>`      | Runtime environment (`dev`, `test`, `prod`).     | `dev`             |
| `--skipDotEnv=<bool>`        | Ignore loading local `.env` file.                | `false`           |

---

## 🛡️ Ensuring Security and Compatibility

1. **Module Compatibility**:  
   The CLI header reports both engine version and module details when loaded, ensuring transparency. In cases of errors or crashes, check the versions listed in the banner for mismatches (e.g., incompatible module version).

2. **Environment Isolation**:  
   By using `.env` files and environment variables for configuration, you can isolate sensitive details like MongoDB URIs without hardcoding values into your commands or codebase.

3. **Error Handling**:  
   Kozen handles module-specific exceptions gracefully, preventing cascading failures across different modules.

4. **For CI/CD Pipelines**:  
   Use `--skipDotEnv=true` to ensure your CLI runs independently of project-level files, preserving system environment settings during automated tests or builds.

---

## 🛠️ Advanced Example

### Using multiple modules and actions in CI:

```bash
export KOZEN_MODULE_LOAD=@kozen/iam-rectification,@kozen/trigger,@kozen/template,@kozen/secret
export KOZEN_STACK=test
kozen --action=iam-rectification:verify --method=SCRAM --permissions=read,write,admin
```

---

## 📚 References

- [Kozen Engine Wiki Documentation](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)
- [Trigger Module Wiki](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki)
- [IAM Rectification Module Wiki](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki)

---

← Previous: [Modules](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Modules) | Next: [Application MCP](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-MCP) →