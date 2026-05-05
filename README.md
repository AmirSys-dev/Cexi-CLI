# Cexi CLI 🚀

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Monorepo](https://img.shields.io/badge/monorepo-supported-orange.svg)
![Platform](https://img.shields.io/badge/platform-Node.js-lightgrey.svg)

> **A powerful Command Line Interface toolset managed as a monorepo.**

## 📋 Overview
Cexi CLI is a robust command-line application built to streamline development workflows. It utilizes a monorepo structure separating applications and core packages for better maintainability and code sharing.

## 🏗 Architecture

```mermaid
graph TD
    User((Developer)) --> CLI[Cexi CLI Interface]
    CLI --> Apps[apps/]
    CLI --> Packages[packages/]
    
    subgraph Monorepo Structure
        Apps --> App1[App 1]
        Apps --> App2[App 2]
        Packages --> Core[Core Utilities]
        Packages --> Config[Shared Configs]
    end
    
    App1 -.-> Core
    App2 -.-> Core
```

## 🛠 Tech Stack
- **Runtime**: Node.js
- **Structure**: Monorepo (`apps/`, `packages/`)
- **Package Manager**: npm/yarn/pnpm

## 📂 Directory Structure
- `apps/` - Contains the main executables and applications.
- `packages/` - Shared libraries, utilities, and configurations used across apps.
- `Src_Code_Claude_ai.zip` - Archived source code backup.

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/AmirSys-dev/Cexi-CLI.git
cd Cexi-CLI
```

### 2. Install Dependencies
Run the installation command at the root level to bootstrap the monorepo:
```bash
npm install
# or
yarn install
```

### 3. Build & Run
```bash
npm run build
npm run dev
```

*(Note: Check the root `package.json` for specific workspace commands)*
