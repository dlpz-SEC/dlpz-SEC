# Hello, I'm David

<a href="https://www.linkedin.com/in/david-l-59a650369/">
  <img src="https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

As a Computer Science and Data Science student, I bridge the gap between traditional Security Operations and modern software engineering. My focus is on replacing manual, repetitive triage with version-controlled detection pipelines and deterministic, explainable verdicts that cut alert fatigue.

## Career Focus

**Target Role:** IT Specialist | SOC Analyst | Detection Engineer

I'm building toward a career in detection engineering. My self-directed work has centered on treating detection like software: writing rules as version-controlled code, testing them automatically before deployment, and validating detection logic against measured outcomes rather than assuming it works. That mindset, prove it, don't assume it, is what I bring to any security operation I join.

I'm targeting IT Specialist, SOC analyst, or detection engineering roles where I can build hands-on experience inside a real security or IT operation, not just my own lab, and grow with a team over the long run. I'm especially interested in where detection engineering intersects with emerging technology as the field evolves.

---

## Featured Projects

### [ADTE: Autonomous Detection & Triage Engine](https://github.com/dlpz-SEC/adte-detection-triage-engine)

`Multi-Source SIEM` `Python` `Flask` `React` `Pytest` `Detection Engineering` `SOC Automation` `MITRE ATT&CK` `NIST 800-61`

An automated first-responder for the SOC alert-triage step. Ingests live Wazuh Indexer (OpenSearch) alerts, live Microsoft Sentinel incidents, and pasted Sentinel-format JSON, scores incidents 0-100 across 5 weighted signals plus 2 additive signals, correlates related alerts into cases, and produces explainable verdicts with per-signal rationale. Triage-only by design: it recommends actions, never executes them.

**Key Components**

- OCSF-inspired normalized incident schema: source-agnostic `events[]` with required per-event `type`, vendor-neutral `auth_status`/`event_risk`, top-level `source`, engine-derived severity (input severity rejected)
- Pluggable source adapters: live Wazuh Indexer (OpenSearch), live Microsoft Sentinel over the Log Analytics Query API (OAuth2 client credentials, KQL join of `SecurityIncident` to `SecurityAlert`), and multi-format auto-detection on `/api/triage` (raw Wazuh or Sentinel alerts accepted directly)
- 5-signal weighted scoring (impossible travel, MFA fatigue, IP reputation, device novelty, login-hour anomaly) with proportional redistribution when a signal is unavailable
- 2 additive signals, aggravators only: file reputation (up to +40, from embedded Wazuh/VirusTotal verdicts or hash lookup) and cluster context (up to +15, from correlated cases); solo non-file alerts score byte-identically to the 5-signal core
- Alert correlation and case management: rolling-window entity correlation on IP, user, and file hash, with ATT&CK kill-chain detection across case members
- Wazuh FIM/VirusTotal malware-pipeline integration: triages file-integrity and malware-conviction alerts and correlates the same hash across hosts into one campaign case
- MITRE ATT&CK end-to-end: native ingestion from Wazuh `rule.mitre.id`, a 42-entry technique/sub-technique map covering 40 distinct techniques, and per-technique provenance in every verdict; NIST SP 800-61 Rev. 3 phase and CSF 2.0 subcategories on every report
- Flask REST API: 30 routes with RBAC, per-route rate limiting, and CORS + CSRF-origin policy; batch triage endpoint with per-alert error isolation
- React SPA (esbuild bundle) with Chart.js, dark/light theme, case view, and cross-view IP navigation
- LLM-assisted narrative summaries via Claude (Anthropic SDK): advisory only, never alters the verdict, deterministic fallback when no key is set
- Threat intel enrichment: AbuseIPDB, VirusTotal, AlienVault OTX (server-side only, bounded cache and per-provider quotas)
- SQLite verdict audit log, analyst FP/TP feedback loop with FP-registry auto-promotion, adversarial prompt-injection test suite
- 13 documented security findings across adversarial audits, all remediated
- 1,172-test suite (56 files) with golden-pinned verdict parity that fails CI on scoring drift

**Status:** Active development. Deployed on Railway. [Live demo](https://autonomousdetection.up.railway.app/#overview)

---

### [Detection-as-Code Pipeline](https://github.com/dlpz-SEC/detection-as-code)

`GitHub Actions` `Sigma Rules` `Python` `CI/CD` `MITRE ATT&CK`

A CI/CD pipeline for managing Sigma detection rules with automated validation, testing, and ATT&CK coverage tracking. Rules are written as code, behaviorally tested in CI, converted to SIEM query languages, and deployed to live Wazuh and Sentinel targets. Enables peer review of detection logic and rollback when rules cause false positives.

**Key Components**

- Rule lifecycle gating: draft → experimental → production → deprecated, with CI requirements per state (7 Sigma rules shipped: 3 production, 4 experimental)
- Behavioral testing in two tiers: offline evaluation against true-positive and benign log samples on every PR, plus functional verification against a live Wazuh engine via the Manager API
- Multi-SIEM conversion: Splunk SPL and Microsoft Sentinel KQL via a parallel CI matrix
- Live deploy paths: native rules to the Wazuh Manager API and a KQL parser plus analytics rules to Microsoft Sentinel over ARM REST, both readback-verified
- Self-built Azure lab as Bicep IaC: Log Analytics workspace, data collection rule, Windows Server event source, and an optional AD DS domain controller
- Confidence-weighted MITRE ATT&CK coverage report and Navigator layer, regenerated on merge
- Production-rule manifest export consumed by ADTE, joining live Wazuh alerts back to rule confidence, tuning notes, and techniques
- 170-test pytest suite

**Status:** In Development

---

### [SOC Threat Hunting Lab](https://github.com/dlpz-SEC/soc-threat-hunting-lab)

`SQLite` `SQL` `Sigma` `KQL` `Behavioral Baselines` `MITRE ATT&CK`

Deterministic, version-controlled authentication threat hunting over a synthetic enterprise dataset. Seven SQL detections with planted ground truth, so detection performance is measured (0.94 precision, 1.00 recall) rather than asserted. Covers the full lifecycle from baseline enumeration through triage and data-integrity validation.

**Key Components**

- Behavioral baselining: per-user geographic and login-hour windows learned from data, with department and global fallbacks
- Seven ATT&CK-tagged detections: unfamiliar country, velocity-gated impossible travel, after-hours access, brute-force success, password spray, failed brute force, and terminated-account activity
- Measured performance: precision and recall computed against planted ground truth by script across 161 login events; CI fails if the published metrics go stale
- Triage queue of 17 findings with severity prioritization and static threat-intel enrichment mirroring ADTE's offline intel ranges
- Asset integrity validation: orphan-device and inventory-mismatch checks so containment never targets the wrong machine
- SIEM translations: Sigma rules plus Splunk SPL and KQL hunting queries
- ADTE handoff: flagged findings scored through ADTE's actual engine offline, comparing manual severities to deterministic 0-100 verdicts
- 46-test pytest suite gated by GitHub Actions

**Status:** In Development

---

## Core Skills & Associated Projects

| **Core Skill Area** | **Associated Projects** |
|----------------------|--------------------------|
| **SIEM & Security Automation** | [Wazuh SIEM + VirusTotal Integration](https://github.com/dlpz-SEC/Wazuh-SIEM-automation-lab), [ADTE: Autonomous Detection & Triage Engine](https://github.com/dlpz-SEC/adte-detection-triage-engine) |
| **Detection Engineering** | [Detection-as-Code Pipeline](https://github.com/dlpz-SEC/detection-as-code) |
| **SQL-Based Threat Hunting** | [SOC Threat Hunting Lab](https://github.com/dlpz-SEC/soc-threat-hunting-lab) |
| **Network Incident Investigation** | [Network Incident Investigation *(tcpdump, Wireshark, Suricata, Incident Report, Hardening)*](https://github.com/dlpz-SEC/network-incident-investigation) · `In Progress` |
| **SOC Triage & IOC Analysis** | [SOC Triage & IOC Analysis Pipeline *(phishing email, IOC extraction, hash investigation, Python automation)*](https://github.com/dlpz-SEC/soc-triage-ioc-pipeline) · `In Progress` |
| **Security Assessment & Compliance** | [Security Assessment Portfolio *(PASTA threat model, security audit, CIA triad, NIST risk scoring)*](https://github.com/dlpz-SEC/security-assessment-portfolio) · `In Progress` |
| **AI/ML Security Research** | Applying detection engineering principles to adversarial ML and prompt injection within the MITRE ATLAS framework · `In Progress` |

---

## Tools

### Network Monitoring & Traffic Analysis
<div>
    <img src="https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white" />
    <img src="https://img.shields.io/badge/-Suricata-EF3B2D?&style=for-the-badge&logo=Suricata&logoColor=white" />
    <img src="https://img.shields.io/badge/-tcpdump-333333?&style=for-the-badge&logo=gnu-bash&logoColor=white" />
</div>

**Analyzing network traffic to detect and investigate security incidents (lab work):**
- Captured and analyzed SYN flood DoS attacks, documenting packet-level IOCs
- Built Wireshark display filters to isolate suspicious DNS queries, beaconing patterns, and cleartext credential exposure
- Configured Suricata IDS with custom alert rules for threat-specific traffic signatures
- Performed pcap analysis to support incident response documentation

---

### SIEM & Detection Platforms
<div>
    <img src="https://img.shields.io/badge/-Wazuh-3C99DC?&style=for-the-badge&logo=wazuh&logoColor=white" />
    <img src="https://img.shields.io/badge/-Microsoft_Sentinel-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-OpenSearch-005EB8?&style=for-the-badge&logo=opensearch&logoColor=white" />
</div>

**Deploying and configuring SIEM platforms for centralized security monitoring:**
- Deployed Wazuh on an Ubuntu 24.04 VM for centralized log collection, alert generation, and endpoint visibility; queried 3,000+ real alerts during development via the Wazuh Indexer (OpenSearch) API on port 9200 with pagination (500 alerts/request)
- Deployed custom Wazuh rules through the Manager API and functionally tested them against the live engine
- Deployed a KQL parser function and two analytics rules to a lab Microsoft Sentinel workspace and validated an encoded-PowerShell detection against real Windows VM telemetry
- Built a live Sentinel adapter for ADTE over the Log Analytics Query API, mapping incident and alert entities into a normalized schema
- Mapped real Wazuh alert fields to a normalized incident schema including MITRE ATT&CK technique extraction, severity classification by rule level, and source IP/user attribution
- Implemented automatic signal weight redistribution when signals are unavailable: Wazuh alerts skip geo and MFA signals, redistributing their combined 55pts proportionally across the 3 remaining evaluable signals, preserving the full 0–100 scoring range

---

### Security Automation & Triage
<div>
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/-Pytest-0A9EDC?&style=for-the-badge&logo=pytest&logoColor=white" />
    <img src="https://img.shields.io/badge/-GitHub_Actions-2088FF?&style=for-the-badge&logo=github-actions&logoColor=white" />
</div>

**Building automated triage pipelines to reduce alert fatigue:**
- Built ADTE (Autonomous Detection & Triage Engine), a deterministic, source-agnostic triage engine with pluggable SIEM adapters (live Wazuh, live Sentinel, pasted JSON), producing 0–100 risk and confidence scores with explainable per-signal verdicts and optional Claude-powered narrative summaries via the Anthropic SDK
- Engineered 5-signal weighted scoring: impossible travel (30pts), MFA fatigue (25pts), IP reputation (20pts), device novelty (15pts), and login hour anomaly (10pts), plus additive file reputation (+40) and cluster context (+15) aggravators that never lower a score
- Kept ADTE recommend-only by architecture: no code path mutates an external system, and every medium/high verdict is flagged for human review
- Designed a deterministic policy that recommends auto-close for low-risk verdicts and escalation with enriched context for high-fidelity alerts
- Integrated multi-source threat intel enrichment (AbuseIPDB, VirusTotal, OTX) with parallel API calls (ThreadPoolExecutor), a bounded per-IP cache, per-provider daily quotas, and private IP short-circuit
- Built a Flask web UI (esbuild-bundled React SPA) including a live alert queue with 300s server-side triage cache, case management view, verdict audit log (SQLite), analyst FP/TP feedback loop with FP auto-promotion to registry, and cross-view IP navigation
- Shipped alert router (Slack webhook with stdout fallback) and auto-ticket pipeline (Linear and Trello) for high/medium risk verdicts; MITRE ATT&CK + NIST 800-61 badges surfaced on all verdict views
- Ran adversarial security audits against an explicit threat model: 13 documented findings, all remediated, including LLM prompt injection hardening, non-blocking rate-limit handling, TLS verification, and request timeouts
- Maintain 1,172 tests across 56 test files covering adapters, signal weight redistribution, enrichment, policy engine, case correlation, LLM assist, feedback loop, MITRE mapping, RBAC, rate limits, and SQL injection via GitHub Actions CI

---

### Operating Systems & Command Line (Linux)
<div>
    <img src="https://img.shields.io/badge/-Linux-FCC624?&style=for-the-badge&logo=linux&logoColor=black" />
    <img src="https://img.shields.io/badge/-Bash-121011?&style=for-the-badge&logo=gnubash&logoColor=white" />
    <img src="https://img.shields.io/badge/-nano-4E9A06?&style=for-the-badge&logo=gnubash&logoColor=white" />
    <img src="https://img.shields.io/badge/-APT_Package_Manager-5E5E5E?&style=for-the-badge&logo=debian&logoColor=white" />
</div>

**Linux administration and security-focused command line operations:**
- Audited file permissions and ownership to identify misconfigurations and privilege issues
- Parsed authentication logs (`/var/log/auth.log`) to detect brute-force attempts and unauthorized access
- Built Bash pipelines with `grep`, `awk`, and `cut` for log filtering and IOC extraction
- Managed user permissions using `chmod`, `chown`, and `umask` following least privilege principles
- Installed and configured security tools (Suricata, tcpdump, Wazuh agents) from command line

---

### Encryption & Key Management
<div>
    <img src="https://img.shields.io/badge/-AES-000000?&style=for-the-badge&logo=verizon&logoColor=white" />
    <img src="https://img.shields.io/badge/-RSA-008000?&style=for-the-badge&logoColor=white" />
    <img src="https://img.shields.io/badge/-PKI-003366?&style=for-the-badge&logoColor=white" />
</div>

**Applied cryptography concepts in security analysis and tool configuration:**
- Analyzed TLS handshakes in packet captures to verify encryption implementation
- Configured HTTPS and certificate validation for security tool deployments
- Evaluated encryption strength in vulnerability assessments (key length, cipher suites)

---

### File & Log Management
<div>
    <img src="https://img.shields.io/badge/-grep-005F87?&style=for-the-badge&logo=gnubash&logoColor=white" />
    <img src="https://img.shields.io/badge/-Filesystem_Hierarchy-333333?&style=for-the-badge&logo=linux&logoColor=white" />
</div>

**Investigating security events through log analysis:**
- Built regex patterns with `grep` to detect failed login clusters, privilege escalation attempts, and suspicious cron activity
- Analyzed `/var/log/auth.log`, `syslog`, and application logs to reconstruct incident timelines
- Correlated log entries across multiple sources to identify lateral movement indicators
- Extracted IOCs from raw logs for threat intelligence enrichment

---

### Databases & Query Languages
<div>
    <img src="https://img.shields.io/badge/-SQL-4479A1?&style=for-the-badge&logo=postgresql&logoColor=white" />
    <img src="https://img.shields.io/badge/-KQL-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-Relational_DBs-336791?&style=for-the-badge&logo=sqlite&logoColor=white" />
</div>

**Writing investigative queries for threat detection and log analysis:**
- Built detection queries for brute-force patterns, anomalous login times, and privilege escalation attempts
- Correlated events across authentication logs, network logs, and endpoint telemetry
- Identified failed login clusters and account lockout patterns indicative of credential attacks
- Wrote KQL hunting queries and analytics rules, deployed to a lab Microsoft Sentinel workspace

---

### Scripting & Detection Engineering
<div>
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/-Bash-121011?&style=for-the-badge&logo=gnubash&logoColor=white" />
    <img src="https://img.shields.io/badge/-PowerShell-5391FE?&style=for-the-badge&logo=powershell&logoColor=white" />
    <img src="https://img.shields.io/badge/-Sigma_Rules-FF6600?&style=for-the-badge&logoColor=white" />
</div>

**Building automation scripts and detection logic for security operations:**
- Writing Python scripts to automate IOC extraction and API lookups
- Integrating VirusTotal API for automated hash reputation checks
- Developing Sigma rules for cross-platform detection logic
- Automated a lab Windows Server domain controller build, AD DS seeding, and authentication telemetry generation with PowerShell in a self-built Azure lab
- Implementing detection-as-code workflows with version control

---

### Frameworks & Governance
<div>
    <img src="https://img.shields.io/badge/-NIST_CSF-802000?&style=for-the-badge&logo=gov.uk&logoColor=white" />
    <img src="https://img.shields.io/badge/-MITRE_ATT%26CK-ED1C24?&style=for-the-badge&logoColor=white" />
    <img src="https://img.shields.io/badge/-MITRE_ATLAS-1A1A2E?&style=for-the-badge&logoColor=white" />
</div>

**Applied security frameworks across detection engineering and AI security research:**
- Understood and applied the six NIST CSF 2.0 core functions: Govern, Identify, Protect, Detect, Respond, Recover
- Used NIST CSF to guide internal security audits and align findings to control categories
- Created and evaluated policies and procedures around asset management and data handling
- Mapped detected activity to MITRE ATT&CK techniques and sub-techniques for threat classification and detection coverage
- Applying MITRE ATLAS to research adversarial threats targeting AI and ML systems, including prompt injection and model evasion

---

## Certifications

<div>
    <img src="https://img.shields.io/badge/-CompTIA_Security%2B_-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" />
    <img src="https://img.shields.io/badge/-Microsoft_SC--200-0078D4?&style=for-the-badge&logo=microsoft&logoColor=white" />
</div>

---

## Education

**Santa Barbara City College**
Data Science & Computer Science

---

## Currently Working On

- AI/ML security research within the MITRE ATLAS framework
- Finalizing remaining ADTE roadmap items: CLI batch mode, KQL rule pack for upstream detection, and SOAR-ready JSON action output for open-source orchestration tools

---

<p align="center">
  <i>Open to Detection Engineering and AI/ML Security Research opportunities</i>
</p>
