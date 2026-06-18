# Fiori App Guide

This guide describes the basic workflow for creating, running, and deploying SAP Fiori Elements / SAPUI5 applications for SAP S/4HANA Cloud Public RAP services.

## Check tools

Open a terminal inside the dev container and run:

```bash
node --version
npm --version
ui5 --version
yo --version
npm list -g --depth=0 @sap/generator-fiori
```

Expected setup:

```text
Node.js 22
npm from the Node.js image
@ui5/cli v4
@sap/generator-fiori
SAP Fiori tools VS Code extension pack
```

## Create a Fiori app

Use the VS Code Command Palette:

```text
Fiori: Open Application Generator
```

Recommended selections:

```text
Application type: SAP Fiori elements
Floorplan: List Report Object Page
Data source: Connect to an SAP System
System: Your SAP S/4HANA Cloud Public tenant
Service: RAP OData V4 UI service
Target folder: apps/
Module name: your-application-name
```

Example result:

```text
apps/order-manager/
  webapp/
  package.json
  ui5.yaml
  ui5-local.yaml
  ui5-deploy.yaml
```

## Run app locally

Go to the generated application folder:

```bash
cd apps/order-manager
npm install
npm start
```

The local preview usually runs on port `8080`.

The dev container forwards the preview port to the host automatically.

## Deploy app

Go to the generated application folder:

```bash
cd apps/order-manager
npm run build
npm run deploy
```

The deployment target should be the SAP S/4HANA Cloud Public ABAP repository.

Before deployment, make sure the generated deployment configuration contains the correct target system, package, and transport request.

## After deployment

After deploying, complete or verify the SAP Fiori launchpad related setup in SAP S/4HANA Cloud Public:

```text
IAM App
Business Catalog
Business Role
Space/Page assignment
```

A deployed application is not automatically visible to end users until launchpad and authorization setup is completed.
