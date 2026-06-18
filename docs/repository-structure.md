# Repository Structure

This repository is a template for developing multiple SAP Fiori Elements / SAPUI5 applications for SAP S/4HANA Cloud Public RAP services in a VS Code Dev Container.

```text
.
├── .devcontainer/
│   ├── devcontainer.json
│   ├── Dockerfile
│   ├── .dockerignore
│   └── certs/
│       ├── README.md
│       └── .gitkeep
│
├── .vscode/
│   ├── settings.json
│   └── extensions.json
│
├── apps/
│   ├── README.md
│   └── .gitkeep
│
├── docs/
│   ├── connection-setup.md
│   ├── fiori-app-guide.md
│   └── repository-structure.md
│
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .npmrc
└── README.md
```

## Folder responsibilities

### `.devcontainer/`

Contains the Docker-based development environment definition.

### `.devcontainer/certs/`

Optional custom CA certificates for organizations using SSL inspection, a corporate proxy, or an internal certificate authority.

### `.vscode/`

Workspace-level VS Code recommendations and editor settings.

### `apps/`

Target folder for generated SAP Fiori Elements / SAPUI5 applications.

### `docs/`

Documentation, examples, and developer guidance.

No separate `config/` or `.local/` folder is provided by this template. Connection guidance, examples, and required information are documented under `docs/`.
