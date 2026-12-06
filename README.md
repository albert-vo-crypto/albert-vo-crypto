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
