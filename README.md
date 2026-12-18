# FlexiCred — Defensive Security / Blue Team (SIEM + Endpoint Detection)

> Defensive (blue‑team) half of the authorized **FlexiCred** college security lab. Where the
> companion repo **flexicred-appsec** *attacks* the application, this repo *detects* those attacks:
> endpoint telemetry with **Sysmon**, centralized detection and alerting in **Elastic Security
> (SIEM)**, and a combined group defence report.

[![Type](https://img.shields.io/badge/engagement-authorized%20lab-blue)](#scope)
[![Focus](https://img.shields.io/badge/focus-blue%20team%20%2F%20SIEM-informational)](#whats-inside)
[![Stack](https://img.shields.io/badge/stack-Elastic%20%2B%20Sysmon-success)](#whats-inside)

---

## TL;DR

Built the detection side of the engagement end to end: deployed **Sysmon** for rich Windows
endpoint telemetry, shipped logs into **Elastic/Kibana**, and authored **detection rules and
alerts** in Elastic Security for the same attack classes proven in the offensive repo (SQLi
probes, injection attempts, auth brute force, suspicious process/endpoint activity). Deliverables
are the step‑by‑step **Elastic SIEM alert‑creation guide**, a **Sysmon integration** write‑up, and
a **combined group defence report**.

---

## Scope

- **Engagement:** authorized college security lab (educational, bounded scope).
- **Environment:** internal lab network (`*.flexicred.internal`), Elastic Security / Kibana SIEM,
  Windows endpoints instrumented with Sysmon.
- **No credentials or customer data** are contained in this repository — the deliverables are
  configuration guides and detection evidence (SIEM dashboards, rule definitions, Sysmon events).

---

## What's inside

| Area | Deliverable |
|------|-------------|
| 🔎 **Elastic SIEM — alert creation** | [docs/elastic-siem](docs/elastic-siem/) — step‑by‑step guide (PDF) + Kibana/Elastic Security screenshots for ingesting data, enabling rules, and building custom detection alerts |
| 🖥️ **Sysmon integration** | [docs/sysmon](docs/sysmon/) — installing & configuring Sysmon for endpoint visibility and forwarding events into the SIEM |
| 📄 **Combined group defence report** | [docs/group-report](docs/group-report/) — the consolidated Group B defensive report |

---

## Detection ↔ attack mapping

The value of this repo is that the detections target the **exact findings** demonstrated in
`flexicred-appsec`. A SOC watching this telemetry would see the offensive PoCs light up:

| Attack (from flexicred-appsec) | Blue‑team signal to alert on |
|--------------------------------|------------------------------|
| Error‑based SQL injection (`q='`, `EXTRACTVALUE`) | Spike of **HTTP 500** on `/api/requests/search` with bodies containing `Exception`/`SELECT`/`FROM`; SQL metacharacters in query params |
| UNION / internal‑origin data dump | `UNION SELECT` patterns; requests to the app origin that **bypass the WAF** (origin vs. edge log correlation) |
| Stored XSS / HTML injection | Payload markup (`<img>`, `on*=`, `<svg>`) stored in the `purpose` field; WAF 403 clusters from one account |
| No brute‑force protection | **N auth failures** per account/IP/ASN in a window on `/api/auth/login` and `/api/auth/verify` |
| `X-Forwarded-For` spoofing | Logged client IP ≠ TCP peer; XFF values that differ from the proxy‑appended hop |
| Path traversal / LFI | `../` sequences and `java.io.IOException` in admin template requests |
| Endpoint / host activity | Sysmon process‑creation, network, and file events correlated in Elastic |

---

## What this demonstrates (for reviewers)

- Hands‑on **Elastic Security / Kibana SIEM**: data ingestion, enabling prebuilt rules, and
  authoring **custom detection rules + alerts**.
- **Sysmon** deployment and tuning for meaningful Windows endpoint telemetry, and forwarding it
  into a centralized SIEM.
- **Purple‑team thinking:** detections are written against real, proven attacks rather than in the
  abstract — see the mapping above and the companion offensive repo.

---

*Companion repository: **flexicred-appsec** — the offensive findings these detections defend against.*
