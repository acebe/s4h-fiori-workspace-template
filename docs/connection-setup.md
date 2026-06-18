# S/4HANA Cloud Public Connection Setup

This template does not contain SAP system connections, credentials, tenant URLs, passwords, tokens, or private keys.

Each developer creates their own SAP S/4HANA Cloud Public connection in VS Code using SAP Fiori tools.

## Connection flow

```text
VS Code Dev Container
  -> SAP Fiori tools
  -> HTTPS
  -> SAP S/4HANA Cloud Public tenant
```

## Add a system connection

1. Reopen the workspace in the dev container.
2. Open the VS Code Command Palette.
3. Run:

```text
Fiori: Open Application Generator
```

4. Choose:

```text
Data source: Connect to an SAP System
```

5. Enter your SAP S/4HANA Cloud Public tenant URL.

Example format:

```text
https://myXXXXXX.s4hana.cloud.sap
```

6. Authenticate using your organization user or SSO flow.
7. Select the published RAP OData V4 UI service.
8. Generate the app under the `apps/` folder.

## Example system information

Use this only as a reference. Do not commit real credentials or secrets.

```json
{
  "name": "S/4HANA Cloud Public Development",
  "alias": "s4-dev",
  "type": "S4HANA_CLOUD_PUBLIC",
  "url": "https://myXXXXXX.s4hana.cloud.sap",
  "usage": [
    "Fiori application generation",
    "Local preview",
    "ABAP repository deployment"
  ],
  "authentication": "Use your organization SSO or SAP Fiori tools authentication flow"
}
```

## Optional proxy example

If your organization requires a corporate proxy, configure it according to your internal IT guidelines.

Example only:

```text
HTTP_PROXY=http://proxy.example.com:8080
HTTPS_PROXY=http://proxy.example.com:8080
NO_PROXY=localhost,127.0.0.1,.s4hana.cloud.sap
```

Do not commit personal or organization-specific proxy credentials.

## Optional custom CA certificates

If your organization uses SSL inspection or an internal certificate authority, place PEM encoded `.crt` files under:

```text
.devcontainer/certs/
```

Then rebuild the dev container.

Do not commit private keys, `.p12`, `.pfx`, passwords, or confidential certificate material.

## Security rules

Do not commit:

```text
usernames
passwords
tokens
private keys
personal certificates
tenant-specific secrets
proxy credentials
.env files with secrets
```

Keep real credentials in secure local tools such as your operating system keychain, VS Code authentication storage, or organization-approved secret management solutions.
