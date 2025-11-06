### 🔧 Example Configuration

An example configuration file (`cfg/config.json`) for pipeline execution:

```json
{
  "project": "demo",
  "stack": "dev",
  "modules": [
     "load": [ "logger", "secret", "trigger", "pipeline", "template"],
     "path": "/home/user/kozen/modules"
  ]
}
```