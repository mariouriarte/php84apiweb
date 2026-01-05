# Symfony Base Web Project

A foundational boilerplate for building full-stack web applications using Symfony.

## 🛠 Prerequisites

*   **Docker**
*   **Docker compose**
*   **make**

## 🚀 Getting Started

### 1. Clone and Install

First of all, set the APPNAME variable in the Makefile. This variable is interpolated in docker compose.yml, containers and other configurations will be set using this variable.

```bash
git clone https://github.com/mariouriarte/php84apiweb
cd <project-directory>
make build
make up

