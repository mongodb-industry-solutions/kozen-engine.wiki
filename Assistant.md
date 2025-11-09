## 🧭 Assistant (IIoC) in Kozen: How to Use the Container Across Modules, Controllers, and Services

Kozen exposes a powerful Inversion of Control (IoC) container as the `assistant` dependency. This container implements the `IIoC` interface and is auto‑registered under the key `IoC`, enabling consistent, testable dependency injection and dynamic service resolution across your application.

### 🧪 What Is `assistant`?

In Kozen, `assistant` is simply an instance of the IoC container injected into your components. You’ll see it passed into constructors (alongside `logger` and other dependencies) and referenced in JSON IoC configs like this:

```json
{ "key": "assistant", "target": "IoC", "type": "ref" }
```

Under the hood, Kozen’s container auto‑registers itself as `IoC`, so any component can receive the container by declaring a dependency with the `ref` type.


## ⚙️ Core Concepts: DI, IoC, Service Locator, Factory Method

### 🧩 Dependency Injection (DI)

- **What**: A component declares what it needs (its dependencies), and the container supplies instances at construction time.
- **How in Kozen**: Via IoC registration plus constructor signatures that accept a final “dependencies object.” The container builds that object from your `dependencies` map.
- **Why**: Improves testability (easy to mock), separation of concerns, and clear contracts.

```ts
export class MyService {
  constructor({ assistant }: { assistant: IIoC }) {
    this.assistant = assistant;
  }
}
```

### 🔄 Inversion of Control (IoC)

- **What**: The control of object creation and wiring is delegated to a container.
- **How in Kozen**: The `IoC` container registers, resolves, and composes your graph. It supports multiple strategies (`class`, `value`, `function`, `action`, `ref`, `alias`, `auto`) and lifetimes (singleton/transient/scoped).
- **Why**: Centralized wiring, dynamic composition, environment‑aware loading, and consistent lifecycle management.

### 🧭 Service Locator (Pragmatic Use)

- **What**: Fetching dependencies by key at runtime from the container.
- **How in Kozen**: `assistant.resolve<T>('some:key')` or `assistant.get(...)` when you need dynamic lookup.
- **Why**: Useful for optional, late‑bound, or conditional services. Use sparingly—prefer DI for primary dependencies.

```ts
const logger = await this.assistant?.resolve<ILogger>('logger:service');
```

### 🏭 Factory Method (and Factories)

- **What**: Encapsulate object creation logic in a dedicated factory.
- **How in Kozen**: Use the `action` type or inject a factory function (via `function`/`action`) to build complex instances. The container also synthesizes a factory in `registerClass` to pass static `args` and the dependency map into constructors.
- **Why**: Complex creation logic, conditional wiring, or multi‑step initialization.

```ts
{
  "key": "complexService",
  "target": "(options, { logger }) => new ComplexService(options, logger)",
  "type": "action",
  "lifetime": "singleton",
  "args": [{ "timeout": 30000 }],
  "dependencies": [{ "target": "logger:service", "type": "ref", "key": "logger" }]
}
```


## 🧱 Where `assistant` Lives: Modules, Controllers, Services

### 📦 Modules

- Base class: `KzModule`
- Pattern: Accept `assistant` via constructor and keep it on `this.assistant`. If not provided, a new container is created (convenient for tests/demos).
- Typical responsibilities: registering module dependencies, importing sub‑modules, and ensuring infrastructure availability.

```ts
export class MyModule extends KzModule {
  constructor(dependency?: { assistant: IIoC }) {
    super(dependency);
    // this.assistant is now available
  }
}
```

Usage inside module flow:

```ts
await this.assistant?.register(config.dependencies);
const logger = await this.assistant?.resolve<ILogger>('logger:service');
```

### 🧰 Controllers

- Base class: `KzController` (e.g., CLI controllers).
- Injection: `assistant` provided through IoC config as a `ref` to `IoC`, often alongside `logger` and other services.
- Use cases: loading help docs, parsing CLI args, coordinating service operations.

IoC config example (transient controller):

```json
{
  "logger:controller:cli": {
    "target": "LoggerCLIController",
    "type": "class",
    "lifetime": "transient",
    "path": "../../../modules/logger/controllers",
    "dependencies": [
      { "key": "assistant", "target": "IoC", "type": "ref" },
      { "key": "logger", "target": "logger:service", "type": "ref" },
      { "key": "srvFile", "target": "core:file", "type": "ref" }
    ]
  }
}
```

### 🧠 Services

- Base class pattern: Many services keep a reference to `assistant` to resolve secondary collaborators on demand.
- Example: `BaseService` accepts `{ assistant, logger }` and exposes a helper to resolve namespaced dependencies.

```ts
export class BaseService {
  protected assistant?: IIoC | null;
  constructor(dependency?: { assistant: IIoC, logger: ILogger }) {
    this.assistant = dependency?.assistant ?? null;
  }
  protected async get<T>(type: string): Promise<T> {
    return await this.assistant!.resolve<T>(this.prefix + type);
  }
}
```


## 🧭 Using `assistant` in Practice

### 🧱 Register and Resolve

```ts
// Register a dependency map
await assistant.register({
  "user:service": {
    "target": "UserService",
    "type": "class",
    "path": "./services",
    "lifetime": "singleton",
    "dependencies": [
      { "target": "IoC", "type": "ref", "key": "assistant" },
      { "target": "logger:service", "type": "ref", "key": "logger" }
    ]
  }
});

// Resolve later
const userService = await assistant.resolve('user:service');
```

### 🧩 Constructor Shapes the IoC Wiring

```ts
export class UserService {
  private assistant: IIoC;
  private logger: ILogger;
  constructor({ assistant, logger }: { assistant: IIoC; logger: ILogger }) {
    this.assistant = assistant;
    this.logger = logger;
  }
}
```

Corresponding IoC snippet:

```json
{
  "target": "UserService",
  "type": "class",
  "path": "./services",
  "dependencies": [
    { "target": "IoC", "type": "ref", "key": "assistant" },
    { "target": "logger:service", "type": "ref", "key": "logger" }
  ]
}
```

### 🔍 Dynamic Lookups (Service Locator–style)

```ts
async ensureLogger() {
  if (!this.logger) {
    this.logger = await this.assistant.resolve<ILogger>('logger:service');
  }
}
```


## 🧠 IoC Features that Matter for `assistant`

### 🧱 Registration Types

- `class`: standard class construction (supports `args` and `dependencies`).
- `value`: raw values or objects.
- `function`: store a function as a value (no invocation).
- `action`: store a factory function that executes on resolve.
- `alias`/`ref`: different forms of referencing other registrations by key.
- `auto`: deferred, pattern‑based registration (lazy load on first `resolve`).

### ⏱️ Lifetimes

- `singleton`: one instance per container.
- `transient`: new instance on each resolve.
- `scoped`: one instance per scope (when used).

### 🧪 Auto‑Registration & Dynamic Import

- Register patterns with `type: "auto"` and optional `regex`.
- Modules load on first resolution; the container figures out ESM/CommonJS via file heuristics.
- Env helpers: `KOZEN_IOC_MOD_SKIP`, `KOZEN_IOC_MOD_TYPE` can hint module type or skip paths.


## ✅ Best Practices

### 🧱 Prefer DI for Core Collaborators

- Inject `assistant` and `logger` explicitly via `dependencies` in IoC configs.

### 🧭 Use Service Locator Selectively

- Dynamic `assistant.resolve()` is great for optional plug‑ins or late‑bound features. Avoid overusing it for core paths—constructor DI gives clearer contracts and easier testing.

### 🧼 Keep IoC Keys Consistent

- Use namespaces like `logger:service`, `user:service`, `core:file` for clarity.

### 🧪 Test with Custom Containers

- Create an `IoC` per test, register mocks via `value`, and resolve your units in isolation.


## 🚀 Quick Recipes

### 🔧 Inject `assistant` into a Controller

```json
{
  "user:controller:cli": {
    "target": "UserCLIController",
    "type": "class",
    "lifetime": "transient",
    "path": "./controllers",
    "dependencies": [
      { "target": "IoC", "type": "ref", "key": "assistant" },
      { "target": "logger:service", "type": "ref", "key": "logger" }
    ]
  }
}
```

### 🏗️ Provide Assistant to a Module

```ts
const module = new MyModule({ assistant });
await module.register(appConfig, runtimeOpts);
```

### 🧱 Build a Composite Service with Factories

```json
{
  "key": "report:builder",
  "target": "(opts, { assistant, logger }) => new ReportBuilder(opts, assistant, logger)",
  "type": "action",
  "lifetime": "singleton",
  "args": [{ "format": "json" }],
  "dependencies": [
    { "target": "IoC", "type": "ref", "key": "assistant" },
    { "target": "logger:service", "type": "ref", "key": "logger" }
  ]
}
```


## 🧰 Troubleshooting Tips

### ❓ “Incorrect dependency injection configuration”

- Ensure the component received `assistant` in its constructor.
- Verify IoC config contains `{ "key": "assistant", "target": "IoC", "type": "ref" }` for that registration.

### ❓ Module not found during auto‑registration

- Check `path`/`file` in your `auto` pattern.
- If ESM/CJS confusion arises, set `KOZEN_IOC_MOD_TYPE` or `KOZEN_IOC_MOD_SKIP` to guide resolution.

### ❓ Logger missing

- Resolve it dynamically as a fallback:

```ts
this.assistant && (this.logger = await this.assistant.resolve<ILogger>('logger:service'));
```


## 🏁 Summary

- `assistant` is your gateway to Kozen’s IoC container (`IIoC`), available everywhere.
- Prefer DI via IoC configs; use Service Locator for dynamic/optional needs.
- Combine lifetimes, registration strategies, and factories to build scalable, testable systems.
- Leverage modules/controllers/services patterns for clean, maintainable architecture.

---

← Previous: [App-MCP](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-MCP) | Next: [Logger](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Logger) →

