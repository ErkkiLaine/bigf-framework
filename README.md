# Business Impact Governance Framework (BIGF) v3.0

[![DOI: BIGF v3.0](https://zenodo.org/badge/DOI/10.5281/zenodo.25234440.svg)](https://doi.org/10.5281/zenodo.25234440)
[![DOI: v2.8.1 Baseline](https://img.shields.io/badge/DOI%20v2.8.1-10.5281%2Fzenodo.25012738-blue)](https://doi.org/10.5281/zenodo.25012738)
[![Spec Portal](https://img.shields.io/badge/Spec%20Portal-bigf--spec.org-0f172a)](https://bigf-spec.org/)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

> *"Talk is cheap. Show me the state machine. If your governance model requires a 15-person meeting to decide who has authority, your architecture is broken. You don't have governance; you have an expensive support group."*

**In plain English:** BIGF v3.0 is a deterministic runtime governance gate and policy compiler for autonomous and multi-agent systems. Rather than relying on advisory guardrails, 15-person escalation meetings, or post-hoc compliance theater, BIGF enforces hard mathematical impact budgets, atomic sub-quota carving across delegated child agents, deterministic quarantine states (`UNCERTAIN_QUARANTINED` / `403 HALT`), and a 3-record cryptographic assurance chain (`CDR-AUTH -> CDR-EXEC -> CDR-OUTCOME`) prior to execution.

---

## Try It: Compiler Studio, Gate & Ecosystem

You can inspect policies, compile rules, and test execution mechanics directly:

* **Specification Portal & Browser Compiler Studio:** [bigf-spec.org](https://bigf-spec.org/) — Compile declarative governance policies into Rego v1 runtime gates and RFC 8785 JCS/SHA-256 policy digests.
* **Compiler Studio & Runtime Gate Repo:** [ErkkiLaine/bigf-gate-studio](https://github.com/ErkkiLaine/bigf-gate-studio)
* **ServiceNow Change & BIA Gate Integration:** [ErkkiLaine/bigf-servicenow-gate](https://github.com/ErkkiLaine/bigf-servicenow-gate)
* **Executive Blast-Radius Simulator:** [ErkkiLaine/bigf-executive-search-simulator](https://github.com/ErkkiLaine/bigf-executive-search-simulator)

---

## What Changed in BIGF v3.0

* **Bounded Multi-Agent Delegation Graphs:** Enforces strict depth, fan-out, and monotonic privilege attenuation across orchestrator-to-subagent delegation trees.
* **Atomic Sub-Quota Carving:** Partitions parent impact budgets across parallel child agents deterministically, preventing race-condition overspend and cumulative blast-radius drift.
* **Deterministic Failure & Quarantine States:** Isolates unverified, timed-out, or telemetry-blind execution paths into `UNCERTAIN_QUARANTINED` or `403 HALT` until explicit reconciliation occurs.
* **3-Record Assurance Chain (`CDR-AUTH -> CDR-EXEC -> CDR-OUTCOME`):** Binds authorization intent, canonical JCS/SHA-256 policy state, and post-execution outcome into a non-repudiable cryptographic trail.
* **12 Canonical Impact Units:** Standardizes operational, financial, data-exfiltration, and infrastructure blast-radius accounting across tools and runtime environments.
* **Regulatory Alignment:** Engineered for deterministic runtime controls aligned with **EU DORA**, **NIS2**, **EU AI Act**, and **ISO/IEC 42001**.

---

## Specification Continuum (v2.4 → v3.0)

* **v3.0 (Current — Dec 2026):** Bounded multi-agent delegation graphs, atomic sub-quota carving across parallel child agents, `UNCERTAIN_QUARANTINED` failure reconciliation, 3-record assurance chain (`CDR-AUTH -> CDR-EXEC -> CDR-OUTCOME`), 12 canonical impact units, and interactive browser Compiler Studio (`DOI: 10.5281/zenodo.25234440`).
* **v2.8.1 (Pre-v3.0 Baseline):** Deterministic Rego v1 runtime gate hardening, DDIL revocation epochs, canonical JCS/SHA-256 policy hashing, and extended conformance test vectors (`DOI: 10.5281/zenodo.25012738`).
* **v2.5 – v2.8 (Evolution Series):** Transition from single-agent static impact thresholds (`v2.4`) to stateful rolling trajectories, non-compensatory priority math ($P = C + U$), fallback/degraded operating envelopes (`200 FALLBACK_BOUNDED`), and cryptographic single-use TCB dispatch.
* **v2.4 & Earlier (Foundational Baseline):** Single-agent deterministic runtime gate (`403 Hard Halt`), BIII integrity score evaluation, and Canonical Decision Record (CDR) hash verification (`DOI: 10.5281/zenodo.22658623`).

---

## Why This Exists: My Attempt at a Resistance

I have spent years inside enterprise IT watching talented engineers drown in process theater, compliance audits that inspect static Word documents instead of running code, and consulting firms billing millions for maturity models that change nothing in production.

I do not claim to hold universal truth, nor is this an attempt to establish academic dogma. **This is simply my personal attempt to build an engineering countermeasure against the governance theater.**

Instead of complaining in coffee rooms or sitting through another consulting assessment, I wanted to build something concrete: an architecture where subjective consensus is replaced by deterministic state machines.

> **"If you're tired of pretending that a meeting is governance, you're already part of the resistance."**

---

## The Problem: The 30-Year Consultant Grift

For three decades, enterprise IT operations have outsourced accountability to endless consulting loops, certification mills, and slide decks:

* **The Billable-Hour Trap:** Why solve a problem with deterministic math when a consultancy can sell you an 18-month maturity assessment, followed by a multi-million-euro implementation that ends with the exact same manual dropdown: `Impact: High`?
* **Meeting-Driven Failure:** Modern incident management treats subjective shouting in a war room as operational telemetry. When an outage hits, people debate whether the business is hurting while impact accumulates in real time.
* **Dead-Tree BIA:** Organizations burn hundreds of hours writing Business Impact Analyses. The moment the auditor signs off, the document is locked away to die, never touching runtime code or deployment pipelines.
* **Metric Inversion:** Service Level Agreements (SLAs) are treated as drivers instead of lagging indicators. Teams play ticket-status ping-pong to pause contract timers while the actual business operation collapses.

---

## Core Axiom: Authority Over Truth

BIGF does not act as a philosophical oracle. It does not waste cycles arguing whether an alert represents "ontological reality."

It solves a single runtime problem:
$$\text{Authority} = f(B, S, T)$$

* **$B$ (Business Impact Anchor):** Cryptographically anchored BIA tolerance parameters and consequence thresholds. BIA leads; SLA lags.
* **$S$ (State & Telemetry):** Canonical, tamper-evident operational state vector and delegation/quota state.
* **$T$ (Time Window):** Discrete, non-drifting temporal boundaries.

At timestamp $T$, the gate evaluates whether an entity holds the mathematical authority to trigger a state transition. If authority cannot be proven, authority is zero.

---

## Architectural Invariants

BIGF enforces strict deterministic invariants at the execution level:

1. **Fail-Closed by Design:** Absence of explicit, verified authority or atomic sub-quota results in immediate execution denial (`403 HALT` or `UNCERTAIN_QUARANTINED`).
2. **Deterministic Canonicalization (RFC 8785):** Payloads and policy artifacts conform to RFC 8785 JSON Canonicalization Scheme (JCS) and SHA-256 digests so structural ambiguity is impossible.
3. **Zero Floating-Point Drift:** Numerical state and quota evaluation run strictly on deterministic arithmetic without floating-point precision drift.
4. **Decoupled Execution & Assurance:** Input validation, policy/quota evaluation, state transition, and `CDR-AUTH -> CDR-EXEC -> CDR-OUTCOME` recording remain cleanly separated and verifiable.

---

## Official Publications & Citation

* **Author:** Erkki Laine ([ORCID: 0009-0007-4605-2737](https://orcid.org/0009-0007-4605-2737))
* **Canonical Zenodo Record (v3.0):** [https://doi.org/10.5281/zenodo.25234440](https://doi.org/10.5281/zenodo.25234440)
* **Pre-v3.0 Baseline (v2.8.1):** [https://doi.org/10.5281/zenodo.25012738](https://doi.org/10.5281/zenodo.25012738)
* **Foundational Concept DOI:** [https://doi.org/10.5281/zenodo.22658623](https://doi.org/10.5281/zenodo.22658623)
* **Zenodo Community:** [Business Impact Governance Community](https://zenodo.org/communities/business-impact-governance/)

---

## Keywords & Semantic Index

`bigf-v3` · `ai-governance` · `multi-agent-delegation` · `atomic-sub-quota` · `uncertain-quarantined` · `cdr-assurance-chain` · `rfc-8785` · `rego-v1` · `dora` · `nis2` · `eu-ai-act` · `iso-42001` · `deterministic-governance`

---

## License & Usage

This work is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)** (see [`LICENSE`](LICENSE)).

* **Permitted:** Sharing, reading, referencing, and evaluating the specification and reference materials for non-commercial research, academic study, and isolated non-production evaluation with proper attribution to **Erkki Laine** and the canonical Zenodo DOI (`10.5281/zenodo.25234440`).
* **Commercial Licensing:** Commercial production deployment, proprietary integration, or commercial distribution requires a separate license from the author via [LinkedIn](https://www.linkedin.com/in/erkki-laine/) or [bigf-spec.org](https://bigf-spec.org/).

> [!IMPORTANT]
> **Reference Pilots & Collaboration:** Independent engineers, architects, and teams evaluating BIGF v3.0 in controlled PoC/MVP or research environments can reach out via **GitHub Issues / Discussions** or **[LinkedIn](https://www.linkedin.com/in/erkki-laine/)** regarding pilot waivers, technical benchmarks, or commercial licensing inquiries.
