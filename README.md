# claude-skill-audit

# Audit Skill for Claude Code

Enterprise-grade auditing skill for Claude Code focused on:

* LGPD
* Privacy Engineering
* Cloud Security
* SaaS Architecture
* AI Memory Systems
* Multi-tenant Systems
* Incident Investigation
* Privacy by Design
* Operational Risk Analysis
* Governance & Compliance

This skill transforms Claude Code into a highly specialized technical auditor capable of analyzing REAL repositories and identifying:

* security vulnerabilities;
* privacy risks;
* LGPD risks;
* architectural flaws;
* retention issues;
* AI memory risks;
* operational risks;
* governance gaps;
* observability problems;
* multi-tenant isolation failures.

---

# Features

## Security Audit

Detects:

* exposed secrets;
* insecure authentication;
* broken authorization;
* weak JWT handling;
* public storage;
* insecure uploads;
* webhook vulnerabilities;
* replay attacks;
* excessive permissions;
* privilege escalation risks.

---

## LGPD & Privacy Audit

Detects:

* excessive retention;
* missing deletion flows;
* missing export flows;
* sensitive data persistence;
* logs containing PII;
* admin overreach;
* unsafe backups;
* missing audit trails;
* unsafe observability.

---

## AI & Memory Systems Audit

Detects:

* persistent emotional memory;
* unsafe embeddings;
* prompt leakage;
* cross-user contamination;
* memory over-retention;
* unsafe context persistence;
* AI operational risks.

---

## Architecture Audit

Analyzes:

* distributed systems;
* queues/workers;
* multi-tenant SaaS;
* cloud architecture;
* observability;
* storage architecture;
* scalability risks;
* governance gaps.

---

# Repository Structure

```text
.claude/
 ├── commands/
 │    └── audit.md
 │
 └── skills/
      └── audit/
           ├── SKILL.md
           ├── CHECKLIST.md
           ├── OUTPUT_FORMAT.md
           ├── HTML_REPORT.md
           └── SEVERITY.md
```

---

# Installation

## Global Installation (Recommended)

### Linux / macOS

```bash
mkdir -p ~/.claude/skills/audit
mkdir -p ~/.claude/commands
```

Copy the files into:

```text
~/.claude/skills/audit/
```

And:

```text
~/.claude/commands/audit.md
```

---

### Windows

Copy the files into:

```text
C:\Users\YOUR_USER\.claude\skills\audit\
```

And:

```text
C:\Users\YOUR_USER\.claude\commands\audit.md
```

---

# Usage

Inside Claude Code:

```text
/audit
```

Or:

```text
Use the audit skill to audit this repository.
```

---

# Generated Outputs

The skill can generate:

* full technical audit;
* risk classification;
* LGPD/privacy analysis;
* security analysis;
* architecture analysis;
* governance analysis;
* standalone HTML reports;
* risk matrices;
* remediation plans.

---

# Example Audit Areas

## Authentication

* JWT validation
* session management
* token leakage
* refresh flow

## Authorization

* RBAC
* tenant isolation
* privilege escalation
* admin abuse

## Storage

* bucket exposure
* encryption
* retention
* lifecycle policies

## Observability

* PII in logs
* token leakage
* unsafe tracing
* excessive telemetry

## AI Systems

* emotional memory persistence
* unsafe embeddings
* prompt leakage
* cross-user contamination

---

# HTML Report

The skill generates modern standalone HTML reports with:

* executive dashboard;
* risk scores;
* severity badges;
* architecture analysis;
* compliance overview;
* remediation plan;
* printable layout.

---

# Severity Levels

| Severity | Meaning                                    |
| -------- | ------------------------------------------ |
| Critical | Immediate catastrophic risk                |
| High     | Major operational/legal risk               |
| Medium   | Moderate risk requiring planned correction |
| Low      | Improvement opportunity                    |

---

# Recommended Use Cases

Ideal for:

* SaaS platforms;
* AI products;
* WhatsApp systems;
* cloud-native systems;
* multi-tenant platforms;
* emotional AI systems;
* religious/community apps;
* systems processing sensitive data.

---

# Important Disclaimer

This skill improves Claude Code auditing capabilities but does NOT replace:

* professional pentests;
* legal counsel;
* formal compliance audits;
* security certifications.

Always validate critical findings manually.

---

# License

MIT
