# Hello, I'm David

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dlpzsec/)

Computer Science student at Santa Barbara City College with CompTIA Security+ and Microsoft SC-200. I build security operations tooling that treats detection like software: rules written as version-controlled code, tested automatically before deployment, and measured against known outcomes.

## Focus

**Security operations and detection engineering.** My projects cover alert triage, Sigma-based detection-as-code, and SQL threat hunting across Wazuh and Microsoft Sentinel. Longer term, I plan to apply detection engineering to AI/ML security under MITRE ATLAS.

---

## Featured Projects

### [ADTE: Autonomous Detection and Triage Engine](https://github.com/dlpz-SEC/adte-detection-triage-engine)

`Python` `Flask` `React` `Pytest` `Wazuh` `Microsoft Sentinel` `MITRE ATT&CK` `NIST SP 800-61`

Triage engine for SOC alerts. Ingests live Wazuh Indexer alerts, live Microsoft Sentinel incidents, and pasted Sentinel-format JSON; scores each incident 0-100 across five weighted signals plus two additive signals; correlates related alerts into cases; and produces explainable verdicts with per-signal rationale. Recommend-only by design: it suggests actions and never executes them.

**Key Components**

- Normalized incident schema (OCSF-inspired): source-agnostic `events[]`, vendor-neutral `auth_status` and `event_risk`, and engine-derived severity (input severity rejected)
- Source adapters: Wazuh Indexer (OpenSearch API) and Microsoft Sentinel (Log Analytics Query API, OAuth2 client credentials, KQL join of `SecurityIncident` to `SecurityAlert`), plus auto-detection of raw Wazuh or Sentinel alerts on `/api/triage`
- Five weighted signals (impossible travel, MFA fatigue, IP reputation, device novelty, login-hour anomaly) with proportional weight redistribution when a signal cannot be evaluated
- Two additive aggravators that can only raise a score: file reputation from embedded Wazuh/VirusTotal verdicts (up to +40) and correlated-case context (up to +15)
- Alert correlation and case management: rolling-window correlation on IP, user, and file hash, with ATT&CK kill-chain detection across case members
- MITRE ATT&CK mapping: native ingestion from Wazuh `rule.mitre.id`, a 42-entry map covering 40 technique and sub-technique IDs, and per-technique provenance in every verdict; NIST SP 800-61 Rev. 3 phase and CSF 2.0 subcategories on every report
- Threat intel enrichment from AbuseIPDB, VirusTotal, and AlienVault OTX, with parallel lookups, a bounded cache, per-provider daily quotas, and non-blocking rate-limit handling
- Flask REST API with 29 routes, role-based access control, per-route rate limiting, and CORS and CSRF-origin policy; batch triage with per-alert error isolation
- React interface with alert queue, case view, verdict audit log (SQLite), and analyst true/false-positive feedback loop
- Optional LLM narrative summaries via the Anthropic SDK: advisory only, never alters the verdict, deterministic fallback when no key is set
- Adversarial security audits against an explicit threat model: 13 documented findings, all remediated
- 1,193 tests across 58 files, with golden-pinned verdict parity that fails CI on scoring drift

**Status:** In development. [Live demo](https://autonomousdetection.up.railway.app/#overview)

---

### [Detection-as-Code Pipeline](https://github.com/dlpz-SEC/detection-as-code)

`Sigma` `GitHub Actions` `Python` `KQL` `Splunk SPL` `Bicep` `MITRE ATT&CK`

CI/CD pipeline for Sigma detection rules. Rules are written as code, behaviorally tested in CI, converted to SIEM query languages, and deployed to Wazuh and Microsoft Sentinel.

**Key Components**

- Rule lifecycle gating (draft, experimental, production, deprecated) with CI requirements per state; 7 Sigma rules shipped (3 production, 4 experimental)
- Two-tier behavioral testing: offline evaluation against true-positive and benign log samples on every pull request, plus functional checks against a live Wazuh engine through the Manager API
- Conversion to Splunk SPL and Microsoft Sentinel KQL in a parallel CI matrix
- Deployment to the Wazuh Manager API and to Microsoft Sentinel over ARM REST (KQL parser and analytics rules), both readback-verified
- Azure lab defined in Bicep: Log Analytics workspace, data collection rule, Windows Server event source, and an optional Active Directory domain controller built and seeded with PowerShell
- Confidence-weighted MITRE ATT&CK coverage report and Navigator layer, regenerated on merge
- Production-rule manifest consumed by ADTE, linking live Wazuh alerts back to rule confidence, tuning notes, and techniques
- 170 tests

**Status:** In development

---

### [SOC Threat Hunting Lab](https://github.com/dlpz-SEC/soc-threat-hunting-lab)

`SQL` `SQLite` `Sigma` `KQL` `Splunk SPL` `MITRE ATT&CK`

Authentication threat hunting over a synthetic enterprise dataset. Seven SQL detections are measured against planted ground truth (0.94 precision, 1.00 recall across 161 login events) instead of being assumed to work.

**Key Components**

- Behavioral baselines: per-user location and login-hour windows learned from the data, with department and global fallbacks
- Seven ATT&CK-tagged detections: unfamiliar country, velocity-gated impossible travel, after-hours access, brute-force success, password spray, failed brute force, and terminated-account activity
- Precision and recall computed by script; CI fails if the published metrics go stale
- Triage queue of 17 findings with severity prioritization and static threat-intel enrichment
- Asset integrity checks for orphaned devices and inventory mismatches
- Sigma rules plus Splunk SPL and KQL translations of the hunts
- Flagged findings scored through ADTE's engine, comparing manual severities to its 0-100 verdicts
- 38 tests, gated by GitHub Actions

**Status:** In development

---

## Skills

| Area | Where it's shown |
|------|------------------|
| **SIEM and alert triage** | [ADTE](https://github.com/dlpz-SEC/adte-detection-triage-engine) (Wazuh, Microsoft Sentinel) |
| **Detection engineering** | [Detection-as-Code Pipeline](https://github.com/dlpz-SEC/detection-as-code) (Sigma, CI/CD, ATT&CK coverage) |
| **Threat hunting** | [SOC Threat Hunting Lab](https://github.com/dlpz-SEC/soc-threat-hunting-lab) (SQL, behavioral baselines) |
| **Query languages** | KQL (ADTE Sentinel adapter, Detection-as-Code), SQL (Threat Hunting Lab), Splunk SPL (generated in both) |
| **Cloud and identity** | Azure lab in Bicep with Log Analytics, data collection rules, and an Active Directory domain controller |
| **Threat intelligence** | AbuseIPDB, VirusTotal, and OTX enrichment in ADTE |
| **Application security** | Threat-modeled audits of ADTE: SSRF, XSS, injection, and denial-of-service fixes; prompt-injection test suite |
| **Frameworks** | MITRE ATT&CK, NIST SP 800-61, NIST CSF 2.0 |

### Tools

<div>
    <img src="https://img.shields.io/badge/-Wazuh-3C99DC?&style=for-the-badge&logo=wazuh&logoColor=white" />
    <img src="https://img.shields.io/badge/-Microsoft_Sentinel-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-OpenSearch-005EB8?&style=for-the-badge&logo=opensearch&logoColor=white" />
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/-Pytest-0A9EDC?&style=for-the-badge&logo=pytest&logoColor=white" />
    <img src="https://img.shields.io/badge/-GitHub_Actions-2088FF?&style=for-the-badge&logo=github-actions&logoColor=white" />
    <img src="https://img.shields.io/badge/-KQL-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-SQL-4479A1?&style=for-the-badge&logo=sqlite&logoColor=white" />
    <img src="https://img.shields.io/badge/-Sigma_Rules-FF6600?&style=for-the-badge&logoColor=white" />
    <img src="https://img.shields.io/badge/-PowerShell-5391FE?&style=for-the-badge&logo=powershell&logoColor=white" />
    <img src="https://img.shields.io/badge/-Bicep-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-Flask-000000?&style=for-the-badge&logo=flask&logoColor=white" />
    <img src="https://img.shields.io/badge/-React-20232A?&style=for-the-badge&logo=react&logoColor=61DAFB" />
    <img src="https://img.shields.io/badge/-Linux-FCC624?&style=for-the-badge&logo=linux&logoColor=black" />
</div>

---

## Certifications

<div>
    <img src="https://img.shields.io/badge/-CompTIA_Security%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" />
    <img src="https://img.shields.io/badge/-Microsoft_SC--200-0078D4?&style=for-the-badge&logo=microsoft&logoColor=white" />
</div>

- CompTIA Security+ (SY0-701), June 2026
- Microsoft Certified: Security Operations Analyst Associate (SC-200), August 2026

---

## Education

**Santa Barbara City College**
A.S., Computer Science (expected 2028)

---

## Currently Working On

- ADTE roadmap: CLI batch mode, Incident Drill UI, a KQL rule pack for upstream detection, and SOAR-ready JSON action output
  <i>Open to Detection Engineering and AI/ML Security Research opportunities</i>
</p>
