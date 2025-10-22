# 🚀 Getting Started with Kozen: Installation and Usage Guide

Kozen is a powerful tool developed by MongoDB Solution Assurance to streamline and automate development processes. This guide details how to install and use Kozen globally and locally with **Node.js** and **Bun**, two popular JavaScript runtime environments.

---

## 🚀 Using Kozen with Node.js

### Installing Node.js
To use Kozen with Node.js, ensure you have Node.js installed on your machine. If Node.js is not installed yet, run the following commands on your terminal:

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

### Global Installation of Kozen
To install Kozen globally, use the following command:

```bash
npm install -g @mongodb-solution-assurance/kozen
```

After installation, you can access Kozen directly from your terminal. Here are some common commands:

1. **Get general help for Kozen**:
   ```bash
   kozen --action=help
   ```

2. **Get specific help for the `trigger` tool within Kozen**:
   ```bash
   kozen --action=trigger:help
   ```

3. **Start the `trigger` tool using a local environment file**:
   ```bash
   kozen --action=trigger:start --envFile=/home/user/.env
   ```

**Note:** Installing Kozen globally is ideal for scenarios where you want a consistent version across different projects and avoid frequent reinstallation.

---

### Local Installation of Kozen
If you prefer to keep your setup project-specific, you can install Kozen locally. Follow these steps:

1. **Initialize a new Node.js project**:
   ```bash
   npm init -y
   ```

2. **Install Kozen locally**:
   ```bash
   npm install @mongodb-solution-assurance/kozen
   ```

To use Kozen within the project, use `npx` to run the executable:

**Example**: Start the `trigger` tool with a local environment file:
```bash
npx kozen --action=trigger:start --envFile=/home/user/.env
```

**Note:** Local installation is beneficial when you need project-specific versions and prefer not to install global dependencies.

---

## 🚀 Using Kozen with Bun

[Bun](https://bun.sh/) is an ultra-fast JavaScript runtime and package manager that works seamlessly with Kozen. Follow these steps to set up Kozen using Bun:

### Installing Bun
1. **Download and install Bun**:
   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. **Load Bun into your shell**:
   Run the following command to update your shell environment:
   ```bash
   source ~/.bash_profile
   ```

3. **Verify Bun installation**:
   Check if Bun is successfully installed:
   ```bash
   bun --version
   ```

---

### Global Installation of Kozen with Bun
To install Kozen globally using Bun:
```bash
bun add -g @mongodb-solution-assurance/kozen
```

After installation, run Kozen using Bun’s syntax:

1. **Start the `trigger` tool with an environment file**:
   ```bash
   bun x @mongodb-solution-assurance/kozen --action=trigger:start --envFile=/home/user/.env
   ```

This will initialize the `trigger` tool and apply the configuration settings from `/home/user/.env`.

---

## 📝 Summary of Best Practices

### **When to Use Global Installation**
- Ideal for individuals or teams consistently working with the same version of Kozen across multiple projects.
- Simplifies usage as Kozen can be accessed directly without involving project-specific setups.

### **When to Use Local Installation**
- Suitable for projects requiring isolated environments.
- Ensures greater control over multiple Kozen versions and avoids dependencies interfering across projects.

### **Why Choose Bun**
- Faster installation and command execution compared to traditional environments.
- Highly optimized performance for JavaScript and TypeScript workloads.

---

## 🎯 Conclusion

Kozen empowers developers to automate tasks efficiently, and with the flexibility to choose between Node.js and Bun, it caters to diverse preferences. Whether you prefer global installations for simplicity or local setups for versioning control, Kozen’s versatility adapts to your workflow.

---

💡 **Pro Tip**: Always document the configuration settings for Kozen in your `.env` file. This ensures seamless execution of your tools across environments.

--- 