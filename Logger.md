## 🧭 Kozen Logger Module: A Complete Guide to Structured, Multi‑Destination Logging

Kozen’s Logger module delivers production‑ready, structured logging with flexible routing to multiple destinations (console, MongoDB, files) and first‑class CLI support. This guide explains how to use the Logger from the command line and programmatically, how configuration impacts behavior, and how to optimize settings for observability and performance.

### 🚀 Quick Start (CLI)

- Log a simple message:

```bash
kozen --action=logger:log --level=info --message="Application started"
```

- Log structured data and track a flow:

```bash
kozen --action=logger:log --level=debug --flow=K2025080509533 \
  --message="User login" --data='{"userId":"123","timestamp":"2025-01-01T10:00:00Z"}'
```

- Log from a JSON file:

```bash
kozen --action=logger:log --level=error --file=./logs/error-report.json
```

- Alternative syntax (explicit controller):

```bash
kozen --module=logger --action=log --level=warn --message="Configuration updated"
```

Key CLI flags:
- **--stack**: Environment id (dev, test, prod). Defaults from `NODE_ENV` or `dev`.
- **--project**: Project id for organization. Defaults to a timestamp id.
- **--config**: Config file path (default `cfg/config.json`).
- **--action**: `log` or `help`.
- **--flow**: Flow id for request/operation tracing.
- **--level**: `ERROR | WARN | INFO | DEBUG | VERBOSE` (default: `debug` for CLI).
- **--message**: Text message.
- **--data**: Structured payload (JSON).
- **--file**: Read JSON data from file.
- **--category**: Tag for filtering (default: `CLI.LOGGER`).
- **--src**: Source location identifier.

### 🧰 Programmatic Usage (Service API)

Use the `LoggerService` for dual output (console + MongoDB) via a hybrid processor.

```ts
import { ILogLevel, LoggerService } from "@mongodb-solution-assurance/kozen";

// Default setup (honors environment overrides)
const logger = new LoggerService();
logger.info("Application started successfully");

// Custom setup
const custom = new LoggerService({
  level: ILogLevel.DEBUG,
  category: "PIPELINE",
  console: { enabled: true, level: ILogLevel.DEBUG },
  mdb: {
    enabled: true,
    uri: "MDB_URI",           // resolves to process.env.MDB_URI
    database: "kozen",
    collection: "pipeline_logs",
    level: ILogLevel.DEBUG
  }
});

custom.error({
  message: "Pipeline execution failed",
  data: { pipelineId: "atlas-basic", error: "Connection timeout" }
});
```

You can dynamically reconfigure at runtime:

```ts
custom.configure({ level: ILogLevel.WARN, category: "PIPELINE" });
```

### 🔢 Log Levels and Thresholds

Kozen supports granular thresholds with `ILogLevel`:
- `NONE (0)`: No logs
- `ERROR (1)`: Only critical errors
- `WARN (2)`: Errors and warnings
- `DEBUG (3)`: Errors, warnings, debug
- `INFO (4)`: All normal logs (general info)
- `ALL (-1)`: All logs including verbose

Filtering rule: a message is logged if its level is less than or equal to the configured processor level, unless explicitly skipped (see “Skip Rules”).

### 🧭 Flows, Categories, and Context

Every log entry includes helpful context fields:
- **flow**: A unique, auto‑generated flow id (or pass your own) to trace multi‑step operations.
- **category**: Logical source identifier (e.g., `APP`, `SECURITY`, `PIPELINE`).
- **data**: Structured payload for rich telemetry (objects/arrays).
- **src**: Optional origin tag to pinpoint the emitting component.

### 🧩 Output Types (Serialization)

Set output format with `type`:
- `object`: Emits plain JS objects (developer‑friendly, default in core Logger).
- `json`: Emits JSON strings (better for ingestion by log aggregators).

CLI and service honor `KOZEN_LOG_TYPE` and configuration overrides. The console processor respects the effective type when printing.

### 🧪 Processors & Destinations

- **ConsoleLogProcessor**: Sends logs to stdout/stderr with appropriate console method per level.
- **MongoDBLogProcessor**: Persists logs to MongoDB; configurable `uri`, `database`, `collection`, and `level`.
- **FileLogProcessor**: Writes logs to file (where used).
- **HybridLogProcessor**: Fans out to multiple processors; continues processing even if one destination fails.

`LoggerService` wires a `HybridLogProcessor` with console and MongoDB based on config and environment flags, and you can add more processors at runtime:

```ts
custom.add(new YourCustomProcessor(...));
```

### ⚙️ Configuration: What Matters and Why

At a glance (service-level):
- **level**: Global threshold for the `Logger` instance (affects all messages unless a processor has its own stricter level).
- **category**: Default category for emitted entries.
- **type**: Output serialization (`json` | `object`).
- **skip**: A regex or string to suppress matching messages (applies per processor through `LogProcessor` base logic).
- **console.enabled**: Toggle console output.
- **console.level / console.skip**: Per‑destination control.
- **mdb.enabled**: Toggle MongoDB output.
- **mdb.uri**: Connection string or env var key (e.g., `"MDB_URI"` → `process.env.MDB_URI`).
- **mdb.database / mdb.collection**: Storage target names.
- **mdb.level**: Per‑destination threshold.

Default IoC config (`src/modules/logger/configs/ioc.json`) enables both console and MongoDB, with:
```json
{
  "mdb": { "enabled": true, "database": "kozen", "collection": "logs", "uri": "MDB_URI", "level": "DEBUG" },
  "console": { "enabled": true, "level": "DEBUG", "skip": "Stack output: \\." }
}
```

How these affect behavior:
- If `console.enabled` is `true`, logs route to console using its own `level` and `skip` rules.
- If `mdb.enabled` is `true` and `uri` resolves, logs are inserted into MongoDB regardless of console success/failure.
- `skip` rules prevent noisy messages from being processed at the processor level (see below).
- `type` influences console formatting (`object` vs `json`); MongoDB always stores structured documents.

### 🌱 Environment Variables (Overrides)

From CLI help and service wiring:
- `KOZEN_CONFIG`: Default for `--config`.
- `KOZEN_ACTION`: Default for `--action`.
- `KOZEN_STACK`: Default for `--stack`.
- `KOZEN_PROJECT`: Default for `--project`.
- `KOZEN_LOG_FILE`: Default for `--file` (e.g., `tmp/report-jest.json`).
- `KOZEN_LOG_LEVEL`: Console processor level override.
- `KOZEN_LOG_LEVEL_REMOTE`: MongoDB processor level override.
- `KOZEN_LOG_CONSOLE_ENABLED`: Enable/disable console output (`true`/`false`).
- `KOZEN_LOG_MDB_ENABLED`: Enable/disable MongoDB output (`true`/`false`).
- `KOZEN_LOG_TYPE`: Output type override (`json` | `object`).
- `MDB_URI`: Mongo connection string (used when `mdb.uri` is `"MDB_URI"`).

Environment overrides take precedence over config for key toggles and levels. This makes it easy to alter logging behavior across environments without changing code.

### 🧼 Skip Rules (Noise Filtering)

Every processor inherits `skip` and level filtering from `LogProcessor`:
- If `skip` is set, the processor compares it against the log message (regex supported). If it matches, the entry is dropped early.
- This is powerful for suppressing known noisy lines (e.g., stack traces) while keeping high‑signal events.

Example from IoC config: `"skip": "Stack output: \\."` filters messages containing `Stack output: .`.

### 🔄 Dynamic Reconfiguration

Use `LoggerService.configure({ level, category })` to change runtime behavior for the in‑memory logger instance (e.g., elevate to `WARN` during incident response). For deep changes (destinations, Mongo settings), create a new service or update your IoC configuration and restart the process.

### 🧵 Async Behavior and Backpressure

`LoggerService` maintains a `stack: Promise<void>[]` of pending processing tasks. For critical shutdowns, you may await `Promise.all(logger.stack)` to flush logs before exiting.

### 🧪 Practical Examples

- Categorized warning:

```bash
kozen --action=logger:log --category=SECURITY --level=warn --message="Failed login attempt"
```

- JSON file ingestion via env defaults:

```bash
# Preconfigure file and level
set KOZEN_LOG_FILE=tmp/report-jest.json
set KOZEN_LOG_LEVEL=ERROR

kozen --action=logger:log --message="Processing test report"
```

- Force JSON output for console ingestion:

```bash
set KOZEN_LOG_TYPE=json
kozen --action=logger:log --level=info --message="JSON formatted output"
```

### 🔐 MongoDB Considerations

- Ensure `process.env.MDB_URI` is set and reachable by the running process.
- Validate database/collection (`kozen/logs` by default in IoC).
- Processor catches and logs insertion errors to avoid crashing the app; however, you should still monitor for failures.

### 📦 Module Registration & IoC

`LoggerModule` (`src/modules/logger/index.ts`) merges CLI and IoC configurations when `config.type === 'cli'`, exposing:
- `logger:controller:cli` → `LoggerCLIController` (transient)
- `logger:service` → `LoggerService` (singleton)

This enables seamless wiring in Kozen’s modular architecture and makes the Logger immediately available via CLI and programmatic injection.

### ✅ Best Practices

- Set `KOZEN_LOG_TYPE=json` in production for aggregator‑friendly output.
- Use categories consistently (`APP`, `SECURITY`, `PIPELINE`) for targeted filtering.
- Tune `console.level` and `mdb.level` independently to minimize noise in hot paths.
- Use `skip` regex rules to suppress low‑value messages.
- Always include `flow` for multi‑step operations; it pays off in debugging.

### ❓ Troubleshooting

- No console output? Check `KOZEN_LOG_CONSOLE_ENABLED` and `console.enabled`.
- Nothing in MongoDB? Ensure `KOZEN_LOG_MDB_ENABLED=true`, `MDB_URI` is set, and network access is allowed.
- Logs look unstructured? Set `KOZEN_LOG_TYPE=object` for dev readability or `json` for ingestion pipelines.
- CLI file ingestion fails? Verify `--file` path or `KOZEN_LOG_FILE` points to valid JSON.

—

Kozen Logger gives you robust, structured logging with zero‑friction configuration. Whether you need developer‑friendly console logs or pipeline‑ready JSON shipped to MongoDB, the module adapts—so you can observe, troubleshoot, and scale with confidence.


---

← Previous: [Assistant](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Assistant) | Next: [Contributing](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Contributing) →
