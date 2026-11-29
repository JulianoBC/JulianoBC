# Juliano Beig Capretz (`JulianoBC`)

**Fullstack Software Engineer · `C# .NET` · `Go (Golang)` · `TypeScript / Astro`**  
*Critical Financial Systems · Multi-Tenant ERPs · Offline-First Edge Architectures · AI-Augmented Engineering*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-juliano--beig--capretz-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/juliano-beig-capretz)
[![Location](https://img.shields.io/badge/Location-Brazil_(Remote_Global_%2F_SP)-1e293b?style=flat-square)](#)

---

### About Me / Sobre Mim

- **Engineering + Business Acumen**: Bachelor's in **Business Administration (UNICAMP)** combined with **Systems Analysis & Development**. I bridge financial/operational rules directly to resilient software architecture.
- **Mission-Critical Experience**: Modernized a B2B ERP serving **40+ franchises** (distributed recurring billing, Braspag/Iugu/Cielo payment orchestration, IoT biometric/facial hardware sync) and architected a production **100% Offline-First Healthtech SaaS** (Go + SQLite WAL + Neon Postgres Outbox Sync + Native Windows Launcher).
- **AI-Augmented Engineering**: I operate LLM coding agents under deterministic governance guardrails (`Living Wiki + automated AST/rule linters`) to deliver squad-level throughput without sacrificing clean architecture.

> **Resumo PT-BR**: Engenheiro de Software Fullstack com formação em **Administração pela UNICAMP** e atuação prática em sistemas de missão crítica: faturamento recorrente para 40+ franquias, gateways de pagamento (**Braspag, Iugu, Cielo**), controle de acesso físico (**Intelbras, Control ID, Almitec**) e plataformas médicas **Offline-First** em **Go + SQLite + PostgreSQL**.

---

### Pinned Architectural Showcase (Vitrine Técnica)

| Repository | Stack | Core Production Pattern Solved |
|---|---|---|
| [**driftbox**](https://github.com/JulianoBC/driftbox) | `Go` · `SQLite WAL` · `Concurrency` | Transactional Outbox Sync Engine: atomic batch claim, exponential backoff, dead-letter queue, LWW conflict resolution & tombstone anti-resurrection. |
| [**tollgate**](https://github.com/JulianoBC/tollgate) | `C#` · `.NET 8` · `Clean Arch` | Multigateway payment orchestrator: integer-cents ledger, transient-vs-business-decline fallback, webhook idempotency & soft-cancel auditing. |
| [**bouncer**](https://github.com/JulianoBC/bouncer) | `Go` · `Living Wiki` · `CI Guardrails` | Deterministic AI-code auditor: file modularity ceiling, zero TypeScript `any`, path hygiene & SQLi checks for agent-assisted workflows. |
| [**airgap-clinic**](https://github.com/JulianoBC/airgap-clinic) | `Architecture` · `ADRs` · `Mermaid` | Healthtech offline-first case study: edge Go nodes, SQLite-to-Postgres outbox sync & auto-rollback Windows launcher (3 Nygard ADRs). |

---

### Core Engineering Stack

- **Backend & Architecture**: `C#` (`.NET Framework`, `.NET 8`, `ASP.NET Core`), `Golang`, `Dapper`, `Entity Framework`, `Clean Architecture`, `Transactional Outbox`, `Hangfire`, `REST APIs`, `Webhooks`
- **Data & Edge Storage**: `SQLite (WAL Mode)`, `PostgreSQL (Neon)`, `MySQL`, `SQL Server`, `IndexedDB / Dexie`
- **Frontend & Desktop**: `TypeScript`, `Astro.js`, `React`, `Tailwind CSS`, `Native Windows System Tray (Go)`
- **Testing & Quality**: `go test`, `xUnit`, `Vitest`, `Playwright`, `GitHub Actions`, `Docker`
