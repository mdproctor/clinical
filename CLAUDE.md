<!-- GENERATED FILE — do not edit directly.
     Edit claude-md.yaml in this repo + platform.yaml in parent,
     then run: python3 ../parent/docs/claude-md/generate.py
     Source: docs/claude-md/template.md + platform.yaml + claude-md.yaml -->

# CLAUDE.md

**Name:** casehub-clinical

## CaseHub Platform Context

**This repo:** Clinical trial safety management — adverse event reporting, SUSAR oversight, IND regulatory compliance, multi-site coordination

**CaseHub** is a 31-repo Quarkus/Java platform for accountable multi-agent AI systems.
Four tiers:
- **Foundation:** platform, ledger, work, qhorus, eidos, neocortex, connectors, worker, ras, desiredstate, iot, pages, mosaic
- **Orchestration:** engine
- **Integration:** agency, claudony, workers, openclaw, ops, chat-app, casehub-langchain4j
- **Applications:** aml, clinical, devtown, life, drafthouse, quarkmind, soc, fsitrading, scaffold

This repo sits in the **applications** tier.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java
**Stack:** Java 21 (on Java 26 JVM), Quarkus 3.39.3

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/clinical

All commits reference an issue — `Refs #N` or `Closes #N`. Before implementation,
check for an active issue. If none, run issue-workflow Phase 1 first.

---

## Routing

| Artifact | Destination | Notes |
|----------|-------------|-------|
| adr | project | `docs/adr/` — promoted at epic close |
| specs | project | `docs/specs/` — promoted at epic close |
| blog | project | `docs/blog/` — promoted at work end |
| plans | workspace | stay permanently |
| design journal | workspace | JOURNAL.md stays permanently |
| snapshots | workspace | stay permanently |
| handover | workspace |  |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Module structure | `docs/guides/contributor-guide.md` | §Module Structure |
| Multi-site coordination | `docs/guides/contributor-guide.md` | §Multi-Site Coordination Structure |
| Two-datasource architecture | `docs/guides/contributor-guide.md` | §Two-Datasource Architecture |
| LedgerEntry subclasses (16) | `docs/guides/contributor-guide.md` | §LedgerEntry Subclasses |
| CBR integration | `docs/guides/contributor-guide.md` | §CBR Integration |
| LLM agent architecture | `docs/guides/contributor-guide.md` | §LLM Agent Architecture |
| Domain model & capability tags | `docs/guides/consumer-guide.md` | §What It Owns |
| REST APIs | `docs/guides/consumer-guide.md` | §REST API |
| RBAC | `docs/guides/consumer-guide.md` | §RBAC |
| Case definitions (YAML) | `docs/guides/consumer-guide.md` | §Case Definitions |
| Memory integration | `docs/guides/contributor-guide.md` | §Memory Integration |
| Web UI architecture | `docs/guides/contributor-guide.md` | §Web UI Architecture |
| Demo infrastructure | `docs/guides/contributor-guide.md` | §Demo Infrastructure |
| CBR domains | `docs/guides/consumer-guide.md` | §CBR Domains |
| Memory domains | `docs/guides/consumer-guide.md` | §Memory Domains |
| Web UI | `docs/guides/consumer-guide.md` | §Web UI |

---

## Build & Test

```bash
mvn install -DskipTests -q              # install all modules
mvn verify                               # full test suite
```

**GitHub Packages:** `server-id: github` at `https://maven.pkg.github.com/casehubio/*`

**Use `mvn` not `./mvnw`** — wrapper not configured.

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

---

## Application Layer Rule

This is an application, not a framework. If the capability requires knowledge of
clinical trials, adverse events, SUSAR reporting, or IND regulatory compliance,
it belongs here. Foundation primitives stay in the foundation.


---

## Critical Gotchas

These cause silent failures — read before making changes in the relevant area.

- **Two-datasource architecture.** Clinical uses `default` (clinical domain) and `qhorus` (qhorus + ledger entities) datasources. Entities in wrong PU cause silent cross-PU association errors.
- **16 LedgerEntry subclasses all in `io.casehub.clinical.app.ledger`.** Must be in the qhorus PU packages. Wrong package = silent PU misassignment.
- **SUSAR deadline enforcement uses WorkItem SLA.** Missing `casehub.work.sla.breach-policy` config silently disables all SLA escalation.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer IntelliJ over Bash for all code navigation. Check availability at session start.


---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
