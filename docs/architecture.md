# datamint — System Design / High-Level Design (HLD)

> A self-serve reporting layer over MongoDB. Non-technical staff generate the reports they need; engineers stop being a human report-API.
>
> *This document describes the design and decisions behind datamint. The product source is private; this is the architecture, not the implementation.*

---

## 1. The Problem

At resource-constrained companies, MongoDB lives behind the engineering team. Every time a non-technical stakeholder — ops, marketing, finance — needs data ("give me all users who redeemed a reward in March, by country"), the request becomes an engineering ticket:

1. A developer interrupts feature work.
2. They write a one-off query or a throwaway endpoint.
3. They export a CSV by hand and send it over.
4. Next week, the same person needs a slightly different cut, and the cycle repeats.

This is slow, doesn't scale, and turns expensive engineers into a manual report API. **datamint removes the engineer from the loop** for routine reporting, while keeping access controlled and the database safe.

---

## 2. What datamint Does (v0.1 scope)

- An organization connects its own MongoDB by pasting a connection string (stored encrypted).
- datamint **auto-detects the schema** of the connected database (collections, fields, types).
- A technical user builds reusable **report templates** — filters, field selection, value mappings (e.g. `status: 1 → "Active"`), and joins across collections.
- **Non-technical users run those templates** on demand and export **CSV**, with no new code or endpoints per report.
- **Org / role management** controls who can build templates vs who can only run them.

---

## 3. High-Level Architecture

```
                         ┌─────────────────────────────┐
                         │        datamint-web          │
                         │     (Next.js 14, React)      │
                         │  template builder · run UI   │
                         └──────────────┬──────────────┘
                                        │  HTTPS / JWT
                                        ▼
                         ┌─────────────────────────────┐
                         │        datamint-api          │
                         │ (Express · TypeScript · Prisma)│
                         │  auth · templates · runner   │
                         └───────┬──────────────┬───────┘
                                 │              │
                  app data       │              │   target data (read-only)
                                 ▼              ▼
                    ┌────────────────────┐  ┌──────────────────────────┐
                    │  Postgres (Neon)   │  │  Customer's MongoDB       │
                    │  users, orgs,      │  │  (connection string is    │
                    │  roles, templates, │  │   encrypted at rest)      │
                    │  encrypted secrets │  │  queried, never written   │
                    └────────────────────┘  └──────────────────────────┘
```

**Two databases, two jobs:**
- **Postgres** holds datamint's *own* application state — users, orgs, roles, report templates, encrypted connection strings. This data is relational and benefits from constraints and transactions.
- **The customer's MongoDB** is the *target* — datamint only ever reads from it to run reports. It is never the place datamint stores its own data.

---

## 4. Key Design Decisions (and why)

### 4.1 Postgres for app data, even though the target is Mongo
The application's own data — orgs, roles, templates, audit records — is highly relational and needs integrity guarantees (a template belongs to an org; a user has exactly one role per org). Postgres gives foreign keys, constraints, and transactions for that. The customer's data being in MongoDB is irrelevant to where datamint keeps *its* state. **Using the right database for each job beats forcing one database to do both.**

### 4.2 Connection strings are encrypted at rest (AES-256-GCM)
A MongoDB connection string is a credential — it contains host, username, and password for someone else's production database. Storing it in plaintext would be a catastrophic breach risk. datamint encrypts every connection string with **AES-256-GCM** before it touches the database, using a key held outside the data store.

Why GCM specifically: it provides **authenticated encryption** — it not only hides the value but detects tampering. A connection string that's been altered in storage will fail to decrypt rather than silently return corrupted data. (See the `aes-256-gcm` demonstrator repo for a standalone implementation of this pattern.)

### 4.3 The target database is read-only
datamint runs queries against the customer's MongoDB but never writes to it. This is a hard boundary: a reporting tool that could modify the source data is a liability. Read-only access keeps the customer's data untouched and limits the blast radius if anything goes wrong.

### 4.4 Templates, not per-report endpoints
The naive design would create a new API endpoint for each report a stakeholder needs — which is exactly the engineering bottleneck datamint exists to remove. Instead, a report is **data**: a stored template (filters + fields + mappings) interpreted by a single generic runner. Adding a new report means saving a new template row, not deploying code.

### 4.5 JWT auth via NextAuth
Stateless JWT keeps the API horizontally scalable — any API instance can validate a request without a shared session store. Roles are encoded so the API can authorize "build template" vs "run only" without an extra lookup on every call.

---

## 5. Data Model (app side, simplified)

```
Org
 ├─ id, name
 └─ has many → Users, Connections, Templates

User
 ├─ id, email, hashed_password
 └─ belongs to Org, has Role (ADMIN | BUILDER | VIEWER)

Connection
 ├─ id, label
 ├─ encrypted_uri      (AES-256-GCM ciphertext)
 ├─ iv, auth_tag       (per-secret, required to decrypt)
 └─ belongs to Org

Template
 ├─ id, name
 ├─ source_collection
 ├─ filters (JSON)     e.g. { country: "IN", redeemedAt: { $gte: ... } }
 ├─ fields (JSON)      which columns to export
 ├─ mappings (JSON)    value translations, e.g. status 1 → "Active"
 └─ belongs to Org, created_by User
```

Note that `encrypted_uri`, `iv`, and `auth_tag` are stored together — GCM needs all three to decrypt, and the IV must be unique per secret.

---

## 6. Request Flow: running a report

1. A VIEWER opens a saved template in `datamint-web` and clicks **Run**.
2. The browser sends the template ID to `datamint-api` with a JWT.
3. The API verifies the JWT and checks the user's role allows running reports in that org.
4. The API loads the template and the associated encrypted connection string from Postgres.
5. It **decrypts** the connection string in memory (AES-256-GCM, using the stored IV + auth tag).
6. It opens a **read-only** connection to the customer's MongoDB.
7. It translates the template's filters/fields/mappings into a MongoDB query, runs it, and streams the results.
8. Results are formatted to **CSV** and returned; the decrypted connection string is discarded from memory.

---

## 7. Security Considerations

- **Secrets never in plaintext at rest** — connection strings are AES-256-GCM encrypted; the encryption key lives in the runtime environment, not the database.
- **Authenticated encryption** — tampering with a stored secret is detectable, not silent.
- **Read-only target access** — datamint cannot mutate customer data.
- **Role-based authorization** — VIEWERs can run but not author templates; only ADMIN/BUILDER can change what gets queried.
- **Per-secret IV** — each connection string is encrypted with a unique initialization vector, so identical strings don't produce identical ciphertext.

---

## 8. What I'd do as it scales (future)

- **Query result caching** for templates run frequently against slow-changing data.
- **Async/queued runs** for very large exports, so a heavy report doesn't block the request cycle (separating heavy work from fast serving — the same pattern I used in the Consumer platform comparison pipeline).
- **Audit log** of who ran/exported what, for compliance.
- **Read-replica targeting** so reporting load never touches the customer's primary.
- **Scheduled reports** delivered on a cron, removing even the "click Run" step.

---

## 9. Stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | Next.js 14, React | SSR + a single framework for UI and routing |
| API | Express, TypeScript, Prisma | Typed, explicit, easy to reason about |
| App DB | Postgres (Neon) | Relational integrity for orgs/roles/templates; serverless Postgres |
| Target DB | Customer's MongoDB | Read-only; the data being reported on |
| Auth | NextAuth (JWT) | Stateless, horizontally scalable |
| Crypto | AES-256-GCM | Authenticated encryption for stored secrets |

---

*Authored by Mahesh Konar. Design shared publicly; product implementation is private.*
