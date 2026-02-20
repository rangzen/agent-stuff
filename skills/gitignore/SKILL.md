---
name: gitignore
description: Create or update a .gitignore file for any project. Scans the project to detect languages, tools, and generated files, then produces a grouped and commented .gitignore. Use when starting a new project, after adding new tools or dependencies, or when the user asks to create or update a .gitignore.
compatibility: Requires Read and Write file access. Works with any language or stack.
metadata:
  author: Cedric L'homme
  version: "1.0"
---

## Instructions

### 1. Scan the project

Read the existing `.gitignore` (if any). Then inspect the project files to detect:

- **Language** — look for `*.py`, `*.js`, `*.ts`, `package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, etc.
- **Tools** — look for `mise.toml`, `.tool-versions`, `docker-compose.yml`, `.claude/`, `.idea/`, `.vscode/`, `Makefile`
- **Package managers** — `uv`, `pip`, `npm`, `yarn`, `pnpm`, `cargo`, `go.sum`
- **Generated outputs** — `dist/`, `build/`, `*.egg-info/`, any runtime data files (e.g. `graph.json`, `*.db`)
- **Credentials** — `.env`, `*.pem`, `secrets.*`, `config.local.*`

### 2. Build the .gitignore

Write only the groups that are relevant. Use this structure:

```
# <Group name>
<entries>

# <Group name>
<entries>
```

**Rules:**
- One `# Comment` header per group
- One blank line between groups
- No blank line between a header and its entries
- No redundant or catch-all entries — only what the project actually needs
- Preserve any existing custom entries when updating

### 3. Standard groups (include only what applies)

#### Credentials
Always include if `.env` or secret files are present or likely.
```
# Credentials
.env
.env.*
!.env.example
```

#### Generated data
Runtime-produced files that should not be committed.
```
# Generated
graph.json
```
Adapt the filenames to the project (e.g. `*.db`, `output/`, `dist/`).

#### Dependencies
Installed package directories.
```
# Dependencies
.venv/
node_modules/
```

#### Tools
Local developer tooling that is machine-specific and should not be shared.
```
# Tools
.claude/
mise.toml
.idea/
.vscode/
```

#### Python
```
# Python
__pycache__/
*.pyc
*.pyo
.pytest_cache/
.mypy_cache/
.ruff_cache/
*.egg-info/
dist/
build/
```

#### Node / JavaScript
```
# Node
dist/
*.log
npm-debug.log*
```

#### OS artefacts
Only include for cross-platform or open-source projects.
```
# OS
.DS_Store
Thumbs.db
```

### 4. Write and explain

Write the final `.gitignore`, then give a one-line explanation for each group you included.
