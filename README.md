# 📦 Mission Control Module Registry

Index of available modules for Mission Control.

## Usage

```bash
# In your Mission Control instance:
curl -s https://raw.githubusercontent.com/julian-yzli/mc-registry/main/registry.json | python3 -m json.tool

# Install a module
./bin/module-install.sh https://github.com/julian-yzli/mc-module-notes
```

## Available Modules

| Module | Description | Status |
|--------|-------------|--------|
| [notes](https://github.com/julian-yzli/mc-module-notes) | Markdown notes, tags, pins | stable |
| [projects-clients](https://github.com/julian-yzli/mc-module-projects) | Clients, projets, ChromaDB | stable |

## Add a Module

Submit a PR adding your module to `registry.json`.
