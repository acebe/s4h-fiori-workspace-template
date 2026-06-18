# S/4HANA Cloud Fiori Dev Container Template

A professional VS Code Dev Container template for developing multiple SAP Fiori Elements / SAPUI5 applications for SAP S/4HANA Cloud Public RAP services.

## Purpose

This repository provides a standardized Docker-based development environment for frontend web application development.

Backend RAP development remains in ADT/Eclipse.

```text
ADT / Eclipse
  -> RAP BO, service definition, service binding, metadata extensions

VS Code Dev Container
  -> Fiori Elements / SAPUI5 webapp development

SAP S/4HANA Cloud Public
  -> OData V4 UI service, ABAP repository deployment, launchpad setup
```

## Host requirements

Install only the following on your host machine:

```text
VS Code
Dev Containers extension
Docker Desktop or compatible Docker runtime
Git
```

Node.js, npm, UI5 CLI, and the Fiori generator are installed inside the dev container.

## Included tooling

```text
Node.js 22
npm from the Node.js image
@ui5/cli v4
@sap/generator-fiori
yo
SAP Fiori tools extension pack
ESLint
Prettier
EditorConfig
XML support
```

## Repository structure

```text
.
├── .devcontainer/
├── .vscode/
├── apps/
├── docs/
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .npmrc
└── README.md
```

Create all generated applications under:

```text
apps/
```

Example:

```text
apps/order-manager
apps/quote-manager
apps/transfer-log-monitor
```

## Getting started

1. Clone this repository.
2. Open the folder in VS Code.
3. Run:

```text
Dev Containers: Reopen in Container
```

4. Read the guide:

```text
docs/fiori-app-guide.md
```

## S/4HANA Cloud Public connection

This template does not contain system connections, credentials, tenant URLs, passwords, tokens, or private keys.

Each developer creates their own connection using SAP Fiori tools in VS Code.

See:

```text
docs/connection-setup.md
```

## Documentation

```text
docs/fiori-app-guide.md
docs/connection-setup.md
docs/repository-structure.md
```

## Security

Do not commit:

```text
credentials
tokens
private keys
personal certificates
proxy credentials
.env files with secrets
tenant-specific secrets
```

If your organization requires custom CA certificates, see:

```text
.devcontainer/certs/README.md
```
