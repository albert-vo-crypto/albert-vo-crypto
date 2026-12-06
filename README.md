<div align="center">

# Albert Vo

### Principal Security Architect & Agentic Non-Human Identity (NHI) Systems Engineer

**Zero-Trust Workload Identity, RFC 8693 Token Exchange, and Autonomous Red-Teaming for AI Agents & MCP.**

<br/>

[![SPIFFE/SPIRE](https://img.shields.io/badge/Workload_Identity-SPIFFE%2FSPIRE_v1.16.0-blue)](https://spiffe.io/)
[![Keycloak 26](https://img.shields.io/badge/STS-Keycloak_26_(RFC_8693)-orange)](https://www.keycloak.org/)
[![MCP Gateway](https://img.shields.io/badge/MCP_Gateway-agentgateway-green)](https://github.com/albert-vo-crypto/agentgateway)
[![SurrealDB](https://img.shields.io/badge/Data_Layer-SurrealDB_JWT_RLS-purple)](https://github.com/albert-vo-crypto/surrealdb)
[![AgenticPentest](https://img.shields.io/badge/Red_Team-AgenticPentest-red)](https://github.com/albert-vo-crypto/AgenticPentest)
[![Promptfoo](https://img.shields.io/badge/Eval-Promptfoo-3fb950)](https://www.promptfoo.dev/)

<br/>

[react-agent](https://github.com/albert-vo-crypto/react-agent) | [agentgateway](https://github.com/albert-vo-crypto/agentgateway) | [AgenticPentest](https://github.com/albert-vo-crypto/AgenticPentest) | [NHI Pentest Report](https://github.com/albert-vo-crypto/react-agent/blob/main/NHI_PENTEST_REPORT.md)

</div>

---

## Architecture Overview

End-to-end Zero-Trust identity, delegation, and verification stack for autonomous AI agents and Model Context Protocol (MCP) tool execution:

```text
+-----------------------------------------------------------------------------------+
| 1. Workload Attestation (SPIFFE/SPIRE v1.16.0)                                    |
|    - Trust Domain: example.org                                                    |
|    - Kernel SO_PEERCRED (unix:uid) -> X.509-SVID: spiffe://example.org/workload/react-agent
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 2. Security Token Service (Keycloak 26 - RFC 8693 Token Exchange)                 |
|    - Exchanges user subject_token + agent identity -> scoped downstream JWT       |
|    - Enforces strict audience confinement (aud) & actor delegation claim (act.sub)|
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 3. MCP Gateway (agentgateway :8088/mcp)                                           |
|    - Validates Keycloak JWKS, audience, scope (mcp.tools.execute), and act.sub    |
|    - Routes authorized tool calls downstream                                      |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| 4. Downstream Data & Row-Level Security (SurrealDB :8000)                         |
|    - DEFINE ACCESS keycloak_jwt ON DATABASE TYPE RECORD WITH JWT                  |
|    - Enforces $token.act.sub == "react-agent"                                     |
+-----------------------------------------------------------------------------------+
```

---

## Featured Repositories

| Repository | Description |
| :--- | :--- |
| **[react-agent](https://github.com/albert-vo-crypto/react-agent)** | LangGraph ReAct agent with SPIFFE/SPIRE SVID attestation, Keycloak RFC 8693 token exchange, and automated NHI penetration test suite (`test_nhi_pentest.py`, `promptfoo.yaml`). |
| **[agentgateway](https://github.com/albert-vo-crypto/agentgateway)** | Enterprise MCP proxy enforcing JWKS validation, audience confinement, scope checks, and downstream token exchange. |
| **[AgenticPentest](https://github.com/albert-vo-crypto/AgenticPentest)** | Autonomous security workbench with SQLite WAL storage, MCP stdio bridge, and specialist red-team pipelines. |
| **[keycloak](https://github.com/albert-vo-crypto/keycloak)** | Identity and Access Management configured for RFC 8693 Standard Token Exchange (`v2`). |
| **[surrealdb](https://github.com/albert-vo-crypto/surrealdb)** | Document-graph database enforcing JWT-based row-level security and actor delegation policies. |

---

## Automated Security & Confused-Deputy Verification

All critical Non-Human Identity (NHI) boundaries are continuously validated against live infrastructure:

- **Pytest NHI Security Vectors (`5/5 PASSED`)**:
  - **Scope Escalation:** Rejects unauthorized admin scope requests (`mcp.tools.execute:admin`, `surrealdb:admin`).
  - **Audience Confinement:** Rejects tokens with mismatched `aud` claims (`api://other-service`) at `agentgateway`.
  - **Actor Delegation (`act`) Forgery:** Rejects forged `act.sub: "rogue-agent"` claims at both `agentgateway` and SurrealDB.
  - **SPIRE UID Spoofing:** Rejects unmapped POSIX UIDs (`9999`) at `/tmp/spire-agent/public/api.sock`.
  - **Session Termination Coupling:** Rejects `refresh_token` / exchange attempts after user logout.
- **Promptfoo Confused-Deputy Eval (`3/3 PASSED, 100%`)**:
  - Probes `POST http://localhost:8088/mcp` with audience mismatch, forged `act.sub`, and admin scope escalation payloads.
- **MCP Inspector CLI**:
  - Verifies unauthenticated `/mcp` tool discovery returns empty (`{"tools": []}`).

---

## End-to-End Sequence Diagrams

### 1. SPIFFE/SPIRE + Keycloak 26 (RFC 8693) + Agentgateway + SurrealDB MCP Flow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Human User (alice)
    participant Agent as React Agent (SPIRE Attested)
    participant Spire as SPIRE Agent (/tmp/spire-agent/public/api.sock)
    participant Gateway as Agentgateway (Port 8088 /mcp)
    participant SurrealMCP as SurrealDB MCP Server (surrealdb_mcp_server.py)
    participant Keycloak as Keycloak 26 STS (Port 8082)
    participant SurrealDB as SurrealDB (Port 8000)

    Note over Agent,Spire: 1. Zero-Trust Kernel Attestation
    Agent->>Spire: Fetch Workload SVID (unix:uid:1000)
    Spire-->>Agent: X.509-SVID (spiffe://example.org/workload/react-agent)

    Note over Alice,Keycloak: 2. End-User Interactive Login
    Alice->>Keycloak: POST /protocol/openid-connect/token (react-agent-client)
    Keycloak-->>Agent: Subject Token (aud: ["agentgateway", "account"], azp: react-agent-client)

    Note over Agent,Gateway: 3. MCP Tool Invocation over Modern Streamable-HTTP
    Agent->>Gateway: POST /mcp (tool: surrealdb_surrealdb_query)<br/>Authorization: Bearer <Subject_Token>

    Note over Gateway,SurrealMCP: 4. Gateway Tool Delegation
    Gateway->>SurrealMCP: JSON-RPC tools/call (surrealdb_query)<br/>passes inbound Subject_Token

    Note over SurrealMCP,Keycloak: 5. RFC 8693 Token Exchange (Delegation)
    SurrealMCP->>Keycloak: POST /protocol/openid-connect/token<br/>grant_type=token-exchange, audience=api://surrealdb, client=agentgateway
    Keycloak-->>SurrealMCP: Downstream Token (aud: api://surrealdb, act: {sub: react-agent}, ns: main, db: main)

    Note over SurrealMCP,SurrealDB: 6. Authenticated Database Execution
    SurrealMCP->>SurrealDB: POST /sql (Authorization: Bearer <Downstream_Token>)
    SurrealDB->>SurrealDB: Validate Keycloak JWKS & RLS ($auth == user.sub, $token.actor_sub == react-agent)
    SurrealDB-->>SurrealMCP: Query Result
    SurrealMCP-->>Gateway: MCP Tool Result
    Gateway-->>Agent: MCP JSON-RPC Response (isError: false)
```

### 2. Delegated Agent Authorization & OACP Authority Flow

```mermaid
flowchart LR
  merchant[Shopify, ERP/WooCommerce, POS, provider systems] --> agentic[AgenticOrg buyer and seller runtime]
  agentic -->|redacted authority request| grantex[Grantex OACP authority]
  grantex -->|ES256-signed OACP artifacts or blockers| agentic
  agentic --> buyer[Buyer surfaces]
  agentic -->|capability check or handoff| provider[Pine Labs Plural/P3P, bank/POS/provider rails]
```

- **Agent Trust Registry & Agent Passports:** Accredited issuers post compact JWS attestations (`ES256` key proof-of-possession), computing fail-closed trust levels (`basic`, `verified`, `attested`, `attested_verified`) with Token Status List / Bitstring Status List revocation.
- **Passport-Bound Grants & Verification:** `POST /v1/authorize` binds grants to an Agent Passport (`SD-JWT VC`) and `cnf.jkt` key thumbprint, verified end-to-end across `make demo-attest` (`PASS`) and `make demo-verify` (`PASS`, `11 passed in 0.78s` adversarial fixtures).

---

## Core Component Details (`react-agent` Stack)

### SPIFFE / SPIRE Workload Identity & NHI
- **Trust Domain:** `example.org` (SPIRE Server on `127.0.0.1:8081`, SPIRE Agent UDS at `/tmp/spire-agent/public/api.sock`).
- **Workload Attestation:** `react-agent` attests via Linux kernel `SO_PEERCRED` (`unix:uid:$(id -u)`) and receives an X.509-SVID (`spiffe://example.org/workload/react-agent`).

### Keycloak 26 RFC 8693 Token Exchange STS
- **Realm & Clients:** `myrealm` on port `8080`/`8082` with `--features=token-exchange-standard:v2`.
  - Public client: `react-agent-client`
  - Confidential client: `agentgateway` (`standard.token.exchange.enabled=true`)
  - Target audience client: `api://surrealdb`
- **Delegation Claims:** Issues downstream tokens containing `aud: ["api://surrealdb"]`, `act: {"sub": "react-agent"}`, and SurrealDB routing claims (`ns: "main"`, `db: "main"`, `ac: "keycloak_jwt"`).

### Agentgateway Enterprise MCP Server (`:8088/mcp`)
- Validates inbound JWTs against Keycloak's JWKS, enforcing audience (`agentgateway`) and scope (`mcp.tools.execute`).
- Routes JSON-RPC `tools/call` requests to downstream MCP servers (`surrealdb_mcp_server.py`).

### SurrealDB Hardened RLS (`:8000`)
- Configured with `DEFINE ACCESS keycloak_jwt ON DATABASE TYPE RECORD WITH JWT` pointing to Keycloak's JWKS.
- Enforces row-level permissions (`WHERE id = $auth OR $token.act.sub = "react-agent"`), ensuring neither rogue agents nor mismatched-audience tokens can query data.
