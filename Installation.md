# Installation Setup

This page documents the software installations and configurations performed during the **first DBMS laboratory session**.  
These tools are required for completing database design, development, and integration tasks throughout the course.

---

## Install IntelliJ IDEA

IntelliJ IDEA is used as the primary Integrated Development Environment (IDE) for backend development.

- Download IntelliJ IDEA from the official website:  
  https://www.jetbrains.com/idea/download/

- Students can use their **university email ID** to obtain **free access to IntelliJ IDEA Ultimate Edition**.

---

## Install Windows Subsystem for Linux (WSL)

WSL provides a Linux environment within Windows, which is required for running database servers and development tools.

### Steps

1. Open **Command Prompt / PowerShell** as Administrator
2. Execute the following command:

```bash
wsl --install
```

## Install Node.js
Node.js is required for running JavaScript-based backend services, database drivers, and development tools.

### Steps

1) Download Node.js from the official website:
https://nodejs.org/

2) Install the LTS (Long Term Support) version

3) Keep all default options enabled during installation

4) Verify the installation:
```bash
node -v
npm -v
```