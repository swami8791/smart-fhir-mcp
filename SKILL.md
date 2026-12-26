---
name: SMART on FHIR R4 Read-Only MCP Connector
description: Read-only SMART on FHIR R4 MCP server for public synthetic healthcare sandboxes that never invents patients, blocks writes, and logs sanitized audit trails.
version: 1.0.0
license: MIT
compatibility: Node.js, npm, TypeScript (or tsx). Local stdio MCP v1 server. FHIR R4 (4.0.1) and SMART App Launch 2.2.0. Public synthetic sandboxes only.
permissions:
  requires:
    - Node.js
  optional:
    - Bearer token or Backend Services JWT credentials
  tools:
    - Terminal / Shell
    - Read Files
    - Write Files
    - Network Access
    - Environment Variables
  file_scopes:
    - ./audit/audit.jsonl
---

# SMART on FHIR R4 Read-Only MCP Connector

A read-only Model Context Protocol (MCP) server for public synthetic FHIR R4 sandboxes. It discovers SMART configuration, checks auth status, searches allowlisted resources, and reads records by ID—without inventing patients, allowing writes, or logging PHI.

## When to Use This Skill
- Testing clinical or healthcare AI agent workflows against public synthetic FHIR R4 sandboxes.
- Verifying SMART on FHIR discovery (`.well-known/smart-configuration`) and Backend Services JWT or open sandbox auth.
- Prototyping read-only healthcare lookup assistants with strict zero-hallucination error handling and audit logs.

## Setup

Run locally over `stdio` (no HTTP port or TCP binding):

```bash
npm install
npm run build
```

Configure your local MCP client:
- **Command:** `node`
- **Args:** `dist/index.js`
- **Dev shortcut:** `npx -y tsx src/index.ts`

### Environment Variables

| Variable | Default | Notes |
| --- | --- | --- |
| `FHIR_ISS` | `https://launch.smarthealthit.org/v/r4/fhir` | Must be in the allowlisted public sandboxes |
| `FHIR_VERSION` | `R4` | Required; refuses to start otherwise |
| `FHIR_AUTH_MODE` | `open` | `open`, `bearer`, or `backend_jwt` |
| `FHIR_WRITE` | `off` | Writes remain off in v1 (no write tools exist) |
| `FHIR_AUDIT_PATH` | `./audit/audit.jsonl` | Append-only JSONL audit log |
| `FHIR_ACCESS_TOKEN` | unset | Used in `bearer` mode |
| `FHIR_CLIENT_ID` | unset | Required in `backend_jwt` mode (alias: `SMART_CLIENT_ID`) |
| `FHIR_PRIVATE_KEY_PEM` | unset | Required in `backend_jwt` mode |
| `FHIR_JWT_KID` | unset | Required in `backend_jwt` mode |
| `FHIR_JWKS_URL` | unset | Optional `jku` header on JWT |
| `FHIR_SCOPE` | five `system/*.rs` types | Override scopes in `backend_jwt` mode |

## Available Tools (Read-Only)

1. **`smart_discover`**: Fetches `{iss}/.well-known/smart-configuration` and returns parsed JSON or an explicit error. Never invents endpoints.
2. **`fhir_auth_status`**: Returns `{ mode, iss, fhir_version: "R4", write: "off", token_present, discovery_ok, last_error? }`. Never prints tokens or private keys.
3. **`fhir_search`**: Runs `GET {iss}/{resourceType}?...` (`_count` default 10, max 50, single page). Returns empty bundles as-is.
4. **`fhir_read`**: Runs `GET {iss}/{resourceType}/{id}`. Returns genuine `404` errors when a record is missing.

### Resource Type Allowlist
- `Patient`
- `Observation`
- `Condition`
- `MedicationRequest`
- `Encounter`

Any other resource type returns `{ ok: false, error: "resourceType not in v1 allowlist" }`.

## Allowlisted Public Sandboxes (ISS)
- `https://launch.smarthealthit.org/v/r4/fhir` (default)
- `https://r4.smarthealthit.org`
- `https://hapi.fhir.org/baseR4`
- `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4` (Epic sandbox)
- `https://fhir-open.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d` (Oracle open sandbox)
- `https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d` (Oracle secure sandbox)

Production EHR ISS URLs are refused.

## Audit Logging & Safety
- Every call appends a line to `./audit/audit.jsonl` with: `ts`, `tool`, `iss`, `mode`, `resourceType`, `id?`, `http_status`, `entry_count?`.
- Never logs resource bodies, tokens, private keys, or patient name/MRN query values.
- **No PHI. No live EHR. Not a medical product.**

## Known Limitations
- FHIR R4 only (R4B and R5 are not supported).
- Read-only v1 (no create, update, delete, or bulk FHIR operations).
- Interactive browser App Launch (authorization code + PKCE) is out of scope.
