# 🚀 Getting Started with Kozen: Installation and Usage Guide

Kozen is a modern and versatile tool developed by MongoDB Solution Assurance that simplifies and automates development workflows. It is compatible with both **Node.js** and **Bun**, offering developers the flexibility to choose their preferred runtime. 

This guide will cover how to install Kozen globally and locally, improve the structure of development workflows, and leverage environment files for configuration.

---

## 🎯 Table of Contents

1. [Why Use Kozen?](#why-use-kozen)  
2. [Using Kozen with Node.js](#using-kozen-with-nodejs)  
   - [Global Installation](#global-installation-nodejs)  
   - [Local Installation](#local-installation-nodejs)  
3. [Using Kozen with Bun](#using-kozen-with-bun)  
   - [Global Installation](#global-installation-bun)  
   - [Local Installation](#local-installation-bun)  
4. [📝 Environment Files Explained](#environment-files-explained)  
5. [Best Practices](#best-practices)  
6. [Conclusion](#conclusion)

---

## 🎯 Why Use Kozen?

Kozen empowers developers by automating repetitive tasks, simplifying configuration management, and providing consistent execution workflows. By integrating Kozen into your toolkit, you gain:

- **Streamlined Automation**: Handle triggers, manage workflows, and run operations effortlessly.  
- **Compatibility**: Works seamlessly with Node.js and Bun.  
- **Flexibility**: Choose between global or local installation based on your project needs.  

---

## 🚀 Using Kozen with Node.js

### Installing Node.js

To use Kozen with Node.js, ensure you have Node.js installed on your machine. If it isn’t installed, follow these steps:

1. **Update your system packages**:
   ```bash
   sudo dnf update -y
   ```

2. **Install Node.js**:
   ```bash
   sudo dnf install -y nodejs
   ```

Verify the installation by running:
```bash
node --version
```

---

### 🌐 Global Installation (Node.js)

Global installation makes Kozen available system-wide, so you can use it across different projects.

1. Install Kozen globally:
   ```bash
   npm install -g @mongodb-solution-assurance/kozen
   ```

2. Common commands after installation:
   - **Get help for Kozen**:
     ```bash
     kozen --action=help
     ```

   - **Get help for the `trigger` tool**:
     ```bash
     kozen --action=trigger:help
     ```

   - **Start the `trigger` tool using an environment file**:
     ```bash
     kozen --action=trigger:start --envFile=/home/user/.env
     ```

**Note:** This installation method is ideal for maintaining a consistent version and avoiding repeated installations.

---

### 🔧 Local Installation (Node.js)

Local installation allows per-project control, enabling you to manage specific versions of Kozen for each project.

1. **Initialize a new Node.js project**:
   ```bash
   npm init -y
   ```

2. **Install Kozen locally**:
   ```bash
   npm install @mongodb-solution-assurance/kozen
   ```

3. Run Kozen locally using `npx`:
   - **Start the `trigger` tool using the environment file**:
     ```bash
     npx kozen --action=trigger:start --envFile=/home/user/.env
     ```

**Note:** With local installation, dependencies remain isolated to the project, reducing the risk of global version interference.

---

## 🚀 Using Kozen with Bun

### Installing Bun

Bun is a fast JavaScript runtime and package manager optimized for building and running JavaScript applications. Follow these steps to install Bun:

1. **Install Bun**:
   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. **Load Bun into your shell**:
   ```bash
   source ~/.bash_profile
   ```

3. **Verify installation**:
   ```bash
   bun --version
   ```

---

### 🌐 Global Installation (Bun)

Just like with Node.js, a global installation of Kozen ensures access across your machine without reinstalling it for every project.

1. Install Kozen globally using Bun:
   ```bash
   bun add -g @mongodb-solution-assurance/kozen
   ```

2. Run Kozen globally with Bun:
   - **Start the `trigger` tool using an environment file**:
     ```bash
     bun x @mongodb-solution-assurance/kozen --action=trigger:start --envFile=/home/user/.env
     ```

This setup allows consistent execution of Kozen across multiple projects.

---

### 🔧 Local Installation (Bun)

Local installation with Bun provides the flexibility of managing dependencies per project.

1. **Initialize Bun in the project**:
   ```bash
   bun init
   ```

2. **Install Kozen locally**:
   ```bash
   bun add @mongodb-solution-assurance/kozen
   ```

3. Run Kozen locally using Bun:
   - **Start the `trigger` tool using the environment file**:
     ```bash
     bun x @mongodb-solution-assurance/kozen --action=trigger:start --envFile=/home/user/.env
     ```

**Note:** Local installation in Bun is ideal for workflows that prioritize isolated dependency management.

---

## 📝 Environment Files Explained

An `.env` file is a simple text file used to store environment variables in the format `VARIABLE=VALUE`, separated by line breaks. Example:  
```
API_KEY=123456abcdef
DB_HOST=localhost
DB_PORT=5432
```

### Key Benefits:
- **Configuration Management**: Centralizes environment settings for tools like Kozen.  
- **Avoid Temporary Variables**: Instead of passing temporary variables via your terminal, you can define them in the `.env` file.  
- **Improved Security**: Reduces the risk of accidentally exposing sensitive data in your command history.  

### Kozen and `.env`:
Using an `.env` file with Kozen is optional. If you choose not to use it, you can pass environment variables directly in the terminal. However, using `.env` files ensures you don’t modify system-level variables while testing or working on specific projects.

---

## 🎯 Best Practices

1. **Global vs Local Installation**:
   - Use **global installation** for simplicity and consistent workflows across your projects.  
   - Use **local installation** for per-project dependency management and better version control.

2. **Environment Management**:
   Always define environment variables in an `.env` file for project-specific settings, but remember this is optional for tools like Kozen. It’s particularly useful if you don’t want to modify system-wide variables.

3. **Choose Bun for Speed**:
   If execution speed matters, Bun is a high-performance choice for running Kozen efficiently.

4. **Test Configurations Regularly**:
   Regularly test your setup by running help commands (e.g., `kozen --action=help`) to ensure everything is configured correctly.

---

## Conclusion

Kozen is a powerful tool designed to streamline development workflows. Whether you prefer **Node.js** or **Bun**, and whether you choose **global** or **local** installation, Kozen adapts to your project’s needs while providing flexibility and automation.  

Adding environment management via `.env` files further enhances your workflow and reduces configuration complexity.

Implementing the practices shared in this guide will help you unlock the full potential of Kozen and improve your productivity while maintaining project-specific environments.

---

**Happy coding with Kozen by MongoDB Solution Assurance Team! 🎯**