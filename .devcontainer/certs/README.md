# Custom CA Certificates

Place PEM encoded `.crt` files in this folder only if your organization uses SSL inspection, a corporate proxy, or an internal certificate authority.

Example:

```text
.devcontainer/certs/organization-root-ca.crt
```

After adding or changing certificates, rebuild the dev container.

Do not store private keys, `.p12`, `.pfx`, passwords, tokens, or confidential certificate material in this repository.
