# 📦 Kozen Framework Modules

The **Kozen Framework** is a powerful and modular ecosystem designed to simplify automation workflows, infrastructure management, testing, and reporting. It leverages a framework-based architecture divided into **internal modules** and **external modules** that provide extensible functionality for dynamic and custom workflows.

Each module in the Kozen framework can be **distributed as an independent NPM package**, allowing seamless integration with your projects and CI/CD pipelines.

## 📜 **Available Modules**

Below is a summary of all the available modules within the Kozen framework:

| **Module**            | **Type** | **Description**                                              | **Wiki Link**                                                                                        |
| --------------------- | -------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Assistant             | Internal | Inversion of Control (IoC) container support                 | [IoC interface](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Assistant)           |
| MCP                   | Internal | AI-powered tools with Model Context Protocol (MCP) support   | [MCP interface](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-MCP)             |
| CLI                   | Internal | Command-Line Interface for pipeline execution and management | [CLI interface](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-CLI)             |
| Logger                | Internal | Structured logging for debugging and metrics tracking        | [Logger Wiki](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Logger)                |
| Secret                | External | Secure storage and retrieval of sensitive data and secrets   | [Secret Manager Wiki](https://github.com/mongodb-industry-solutions/kozen-secret/wiki)               |
| IAM Rectification     | External | Identity and Access Management (IAM) rectification tools     | [IAM Rectification Wiki](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki) |
| Trigger Management    | External | Event-based trigger system for automating pipeline workflows | [Trigger Wiki](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki)                     |
| Reporting & Analytics | External | Data collection, reporting, and visualization module         | [Report Wiki](https://github.com/mongodb-industry-solutions/kozen-report/wiki)                       |
| Template System       | External | JSON template creation and validation system                 | [Template Wiki](https://github.com/mongodb-industry-solutions/kozen-template/wiki)                   |
| Pipeline Engine       | External | The core pipeline execution and management framework         | [Pipeline Wiki](https://github.com/mongodb-industry-solutions/kozen-pipeline/wiki)                   |

---

---

## **Internal Modules**

The following internal modules are core components of the **Kozen Framework**. These are foundational modules that serve as the building blocks for pipeline orchestration, automation logic, and seamless infrastructure management.

### 1. **MCP AI Tools**

This module integrates **Artificial Intelligence (AI)** capabilities within Kozen, enabling smart decision-making and optimization in pipeline workflows. Use MCP AI Tools for predictive analytics, task recommendations, and advanced insights.

**Features:**

- AI-based pipeline orchestration
- Intelligent resource optimization
- Automated task prioritization

---

### 2. **CLI**

The CLI module serves as the primary **command-line interface** for the Kozen Framework. It allows users to execute predefined templates, run pipelines, manage infrastructure, and trigger reports directly from the terminal.

**Features:**

- Execute pipeline actions (deploy, validate, undeploy, etc.)
- Pass parameters and configuration files for dynamic pipeline executions
- Debug pipelines and monitor execution logs

---

### 3. **Secret**

The Secret module provides secure management and retrieval of sensitive data used in pipelines and components. It supports **multi-provider secret integration**, ensuring robust security for sensitive credentials and environmental variables.

**Features:**

- Integration with **AWS Secrets Manager**, **MongoDB**, and **Azure Key Vault**
- Secure storage and retrieval of API keys, passwords, and configuration secrets
- Extensible design for custom implementations

---

### 4. **Logger**

The Logger module offers flexible logging capabilities for tracking pipeline execution and debugging. It supports **multi-destination logging** and structured logging for better context understanding and debugging.

**Features:**

- Support for logging to files, databases, or external systems
- Structured log entries with execution details
- Configurable logging levels (`error`, `warn`, `info`, `debug`)

---

### 5. **Help (Docs)**

The Help (Docs) module provides an organized system for documenting templates, components, and pipeline usage. It ensures that developers and users easily access usage examples, configuration guidelines, and troubleshooting advice.

**Features:**

- CLI-based documentation access (`--action=help`)
- Integrates well with other modules for consistent developer experience
- Acts as a lightweight Wiki system for quick reference

---

## **External Modules**

The Kozen Framework is supplemented by several **external modules**, each designed for specific functionality. These modules are designed, distributed, and versioned independently as **NPM packages**, allowing teams to selectively integrate only the necessary functionality into their projects. They are often hosted in separate repositories, enhancing their modularity and extensibility.

### 1. **[Kozen IAM Rectification](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki)**

This module provides tools to automate **identity and access management rectification** processes. It helps ensure secure access and compliance across cloud resources by scanning, reconciliation, and reporting IAM configurations.

**Features:**

- Automatically identify and rectify IAM misconfigurations
- Generate compliance reports for user permissions and policies
- Integrates seamlessly with Kozen Pipelines for IAM-related testing

---

### 2. **[Kozen Trigger](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki)**

The Kozen Trigger module is used for setting up **event-based triggers** to automate pipeline actions. Perfect for scenarios where pipelines need to be executed based on external conditions, time schedules, or specific actions.

**Features:**

- Automation using event-based triggers (webhooks, cron jobs, etc.)
- Dynamic integration with Kozen pipelines
- Ideal for CI/CD workflows that rely on external actions

---

### 3. **[Kozen Reporting](https://github.com/mongodb-industry-solutions/kozen-report/wiki)**

Enables advanced **report generation and analytics** for pipeline executions. This module integrates with MongoDB Charts, letting you visualize pipeline metrics and produce performance summaries.

**Features:**

- Aggregate and analyze pipeline results
- Generate reports from pipeline executions
- Visualize data via MongoDB Charts for detailed insights

---

### 4. **[Kozen Template](https://github.com/mongodb-industry-solutions/kozen-template/wiki)**

The Kozen Template module simplifies **custom template creation and management** for pipelines. It acts as the foundation for defining reusable configurations that power dynamic and automated workflows.

**Features:**

- Create and manage reusable JSON templates for pipelines
- Validate templates against schema definitions
- Integrates seamlessly with TemplateManager systems

---

### 5. **[Kozen Pipeline](https://github.com/mongodb-industry-solutions/kozen-pipeline/wiki)**

The main engine powering dynamic pipelines, **Kozen Pipeline** connects all internal and external modules to provide a fully operational execution framework. It's a standalone framework that enables IaC to automate infrastructure and testing workflows.

**Features:**

- Execute templates with CLI commands or programmatically via Code
- Orchestrate pipelines with sequential or parallel components
- Monitor and collect data from every pipeline action for analytics

---

## 🛠️ **How Modules Work Together**

The **Kozen Framework** is designed to operate as a unified system where **internal modules** power core functionalities and **external modules** extend capabilities. The internal modules act as the backbone of Kozen, while external modules support specialized needs such as IAM rectification, external trigger management, reporting, and more.

### **Example Workflow**

An example pipeline execution using multiple modules could look like this:

1. **Pipeline Initiation:** A template stored in **Kozen Template** defines the pipeline workflow, including testing and infrastructure components.
2. **Secret Management:** The pipeline fetches secure credentials like API keys or cloud provider secrets using **Kozen Secret**.
3. **Infrastructure Deployment and Testing:** Pipeline triggers components like **AtlasComponent** (MongoDB deployment), **CLIComponent** (command execution), or **TestingComponent** (test execution).
4. **Logging:** Detailed logs are captured by the **Kozen Logger** for debugging and analytics purposes.
5. **Data Collection:** Pipeline execution data is stored in MongoDB by Kozen for analysis.
6. **Report Generation:** **Kozen Reporting Module** analyzes stored data, generates report summaries, and creates visual dashboards.

---

## ❓ **Where to Start**

If you're new to Kozen, here are some recommended starting points:

1. **Learn About Kozen Pipeline:** Read the [Kozen Pipeline Wiki](https://github.com/mongodb-industry-solutions/kozen-pipeline/wiki) to explore how pipelines work.
2. **Create or Use Templates:** Check out the [Kozen Template Wiki](https://github.com/mongodb-industry-solutions/kozen-template/wiki) to learn how to define reusable pipeline templates.
3. **Generate Reports:** Dive into analytics with the [Kozen Report Wiki](https://github.com/mongodb-industry-solutions/kozen-report/wiki).
4. **Rectify IAM Configurations:** Automate IAM fixes with the [Kozen IAM Rectification Wiki](https://github.com/mongodb-industry-solutions/kozen-iam-rectification/wiki).
5. **Explore Triggers:** Automate your pipelines via webhooks or scheduled events with the [Kozen Trigger Wiki](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki).

---

## 🛠️ **Contribute and Extend**

Kozen is built with extensibility at its core, allowing you to create new modules or improve current ones. Whether it's extending secret management, integrating a new orchestration framework, or building additional components, you can take Kozen to the next level.

📖 Learn how to contribute: **[Contributing Guide](contributing.md)**

---

## 🔮 **Future Roadmap**

Kozen’s modular design allows for continuous growth and evolution. Here are upcoming plans for the framework:

- **Unified Module Distribution**: All modules will be packaged as standalone **NPM packages** for maximum usability.
- **Dashboard Integration**: Centralized interface for managing pipelines and modules.
- **ML-Powered Recommendations**: AI-based suggestions for optimizing workflows and configurations.
- **Multi-Cloud Strategy**: Simplify complex hybrid cloud execution through pluggable multi-cloud modules.

---

## 📢 **Get Support**

Have questions, feedback, or just want to learn more?  
Reach out to us through the following channels:

- **GitHub Issues:** [Report Issues](https://github.com/mongodb-industry-solutions/kozen-engine/issues)
- **GitHub Discussions:** [Join the Discussion](https://github.com/mongodb-industry-solutions/kozen-engine/discussions)
- **Documentation:** Explore more in the **[Kozen Wiki](../)**

---

Kozen Framework provides the foundation for **automation enthusiasts** and **DevOps engineers** looking to redefine their workflows. Let's build scalable solutions together! 💡

---

← Previous: [Configuration](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Configuration) | Next: [Application CLI](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/App-CLI) →
