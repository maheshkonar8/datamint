# datamint

A self-serve reporting layer over MongoDB. Non-technical staff generate the reports they need; engineers stop being a human report-API.

> **Note:** datamint is an in-development SaaS product. The source code is private. This repository shares the **system design** behind it.

## Read the design

- **[System Design / HLD →](docs/architecture.md)** — the problem, architecture, the two-database design and why, AES-256-GCM secret encryption, request flow, and scaling plan.

## Related demonstrator repos

The patterns described in the HLD are implemented as standalone, runnable demos:

- **aes-256-gcm-secrets** — the authenticated-encryption pattern used to store connection strings.

---

*Designed and built by Mahesh Konar.*
