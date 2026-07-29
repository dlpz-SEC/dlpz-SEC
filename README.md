# Hello, I'm David

<a href="https://www.linkedin.com/in/david-l-59a650369/">
  <img src="https://img.shields.io/badge/LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

As a Computer Science and Data Science student, I bridge the gap between traditional Security Operations and modern software engineering. My focus is on replacing manual, repetitive analysis with version controlled pipelines and deterministic triage engines that eliminate alert fatigue at scale.

## Career Focus

**Target Role:** IT Specialist | SOC Analyst | Detection Engineer | AI/ML Security Researcher/Engineer 

I'm building toward a career in detection engineering, with a longer-term focus on AI/ML security research. My self-directed work has centered on treating detection like software: writing rules as version-controlled code, testing them automatically before deployment, and validating detection logic against measured outcomes rather than assuming it works. That mindset, prove it, don't assume it, is the same one I want to eventually apply to securing AI systems, particularly around adversarial ML and prompt injection, using frameworks like MITRE ATLAS as that space matures.

Near-term, I'm targeting IT specialist, SOC analyst, or detection engineering roles where I can build hands-on experience inside a real security or IT operation, not just my own lab. Long-term, I'm working toward specializing in AI/ML security research/engineering as that field develops and as my foundational experience deepens.

---

## Featured Projects

### [ADTE — Autonomous Detection & Triage Engine](https://github.com/dlpz-SEC/adte-detection-triage-engine)

`Multi-Source SIEM` `Python` `Flask` `React` `Pytest` `Detection Engineering` `SOC Automation` `MITRE ATT&CK` `NIST 800-61`

Deterministic, source-agnostic triage engine for security incidents. Ingests live Wazuh Indexer (OpenSearch) alerts and Sentinel-format JSON, scores incidents 0-100 across 5 weighted signals plus 2 additive signals, correlates related alerts into cases, and produces explainable verdicts with per-signal rationale. Triage-only by design: it recommends actions, never executes them.

**Key Components**

- OCSF-inspired normalized incident schema: source-agnostic `events[]` with required per-event `type`, vendor-neutral `auth_status`/`event_risk`, top-level `source`, engine-derived severity (input severity rejected)
- Pluggable source adapters: live Wazuh Indexer (OpenSearch), Sentinel incident-format JSON, and multi-format auto-detection on `/api/triage` (raw Wazuh or Sentinel alerts accepted directly)
- 5-signal weighted scoring (impossible travel, MFA fatigue, IP reputation, device novelty, login-hour anomaly) with proportional redistribution when a signal is unavailable
- 2 additive signals, aggravators only: file reputation (up to +40, from embedded Wazuh/VirusTotal verdicts or hash lookup) and cluster context (up to +15, from correlated cases); solo non-file alerts score byte-identically to the 5-signal core
- Alert correlation and case management: rolling-window entity correlation on IP, user, and file hash, with ATT&CK kill-chain detection across case members
- Wazuh FIM/VirusTotal malware-pipeline integration: triages file-integrity and malware-conviction alerts and correlates the same hash across hosts into one campaign case
- MITRE ATT&CK end-to-end: native ingestion from Wazuh `rule.mitre.id`, a 42-entry technique/sub-technique map, and per-technique provenance in every verdict; NIST 800-61 phase on every report
- Flask REST API: 24 routes with RBAC, per-route rate limiting, and CORS + CSRF-origin policy; batch triage endpoint with per-alert error isolation
- React SPA (9 views, esbuild bundle) with Chart.js, dark/light theme, and cross-view IP navigation
- LLM-assisted narrative summaries via Claude (Anthropic SDK): advisory only, never alters the verdict, deterministic fallback when no key is set
- Threat intel enrichment: AbuseIPDB, VirusTotal, AlienVault OTX (server-side only, bounded cache and per-provider quotas)
- SQLite verdict audit log, analyst FP/TP feedback loop with FP-registry auto-promotion, adversarial prompt-injection test suite
- 669-test suite (34 files) with golden-pinned verdict parity that fails CI on a 1-point scoring drift

**Status:** Active development. Deployed on Railway.

---

### [Detection-as-Code Pipeline](https://github.com/dlpz-SEC/detection-as-code)

`GitHub Actions` `Sigma Rules` `Python` `CI/CD` `MITRE ATT&CK`

Version-controlled detection engineering workflow. Sigma rules are written as code, validated and behaviorally tested in CI, converted to SIEM query languages, and tracked against MITRE ATT&CK with confidence weighting. Enables peer review of detection logic and rollback when rules cause false positives.

**Key Components**

- Rule lifecycle gating: draft → experimental → production → deprecated, with CI requirements per state
- Behavioral testing in two tiers: offline evaluation against true-positive and benign log samples on every PR, plus functional verification against a live Wazuh engine via the Manager API
- Multi-SIEM conversion: Splunk SPL and Microsoft Sentinel KQL via a parallel CI matrix
- Confidence-weighted MITRE ATT&CK coverage report and Navigator layer, regenerated on merge
- Production-rule manifest export consumed by ADTE, joining live Wazuh alerts back to rule confidence, tuning notes, and techniques

**Status:** In Development

---

### [SOC Threat Hunting Lab](https://github.com/dlpz-SEC/soc-threat-hunting-lab)

`SQLite` `SQL` `Sigma` `KQL` `Behavioral Baselines` `MITRE ATT&CK`

Deterministic, version-controlled threat hunting over synthetic enterprise data. Seven SQL detections with planted ground truth, so detection performance is measured (0.94 precision, 1.00 recall) rather than asserted. Covers the full lifecycle from baseline enumeration through triage and data-integrity validation.

**Key Components**

- Behavioral baselining: per-user geographic and login-hour windows learned from data, with department and global fallbacks
- Seven ATT&CK-tagged detections: unfamiliar country, velocity-gated impossible travel, after-hours access, brute-force success, password spray, failed brute force, and terminated-account activity
- Measured performance: precision and recall computed against planted ground truth by script; CI fails if the published metrics go stale
- Triage queue with severity prioritization and static threat-intel enrichment mirroring ADTE's offline intel ranges
- Asset integrity validation: orphan-device and inventory-mismatch checks so containment never targets the wrong machine
- SIEM translations: Sigma rules plus Splunk SPL and KQL hunting queries
- ADTE handoff: flagged findings scored through ADTE's actual engine offline, comparing manual severities to deterministic 0-100 verdicts
- 46-test pytest suite gated by GitHub Actions

**Status:** In Development

---

## Core Skills & Associated Projects

| **Core Skill Area** | **Associated Projects** |
|----------------------|--------------------------|
| **SIEM & Security Automation** | [Wazuh SIEM + VirusTotal Integration](https://github.com/dlpz-SEC/Wazuh-SIEM-automation-lab), [ADTE — Autonomous Detection Triage Engine](https://github.com/dlpz-SEC/adte-detection-triage-engine) |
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
    <img src="https://img.shields.io/badge/-Zeek-777BB4?&style=for-the-badge&logo=Zeek&logoColor=white" />
    <img src="https://img.shields.io/badge/-tcpdump-333333?&style=for-the-badge&logo=gnu-bash&logoColor=white" />
</div>

**Analyzing network traffic to detect and investigate security incidents:**
- Captured and analyzed SYN flood DoS attacks, documenting packet-level IOCs
- Built Wireshark display filters to isolate suspicious DNS queries, beaconing patterns, and cleartext credential exposure
- Configured Suricata IDS with custom alert rules for threat-specific traffic signatures
- Used Zeek to generate connection logs and extract metadata for timeline reconstruction
- Performed pcap analysis to support incident response documentation

---

### SIEM & Detection Platforms
<div>
    <img src="https://img.shields.io/badge/-Wazuh-3C99DC?&style=for-the-badge&logo=wazuh&logoColor=white" />
    <img src="https://img.shields.io/badge/-Azure_Sentinel-0078D4?&style=for-the-badge&logo=microsoft-azure&logoColor=white" />
    <img src="https://img.shields.io/badge/-OpenSearch-005EB8?&style=for-the-badge&logo=opensearch&logoColor=white" />
</div>

**Deploying and configuring SIEM platforms for centralized security monitoring:**
- Deployed Wazuh on Ubuntu 24.04 VM for centralized log collection, alert generation, and endpoint visibility — queried 3,000+ real alerts via the Wazuh Indexer (OpenSearch) API on port 9200 with pagination (500 alerts/request)
- Developed a Sentinel mock adapter for alert normalization and triage pipeline testing, with full incident schema mapping and downstream scoring compatibility
- Mapped real Wazuh alert fields to a normalized incident schema including MITRE ATT&CK technique extraction, severity classification by rule level, and source IP/user attribution
- Implemented automatic signal weight redistribution when signals are unavailable — Wazuh alerts skip geo and MFA signals, redistributing their combined 55pts proportionally across the 3 remaining evaluable signals, preserving the full 0–100 scoring range
- Configured alert rules and dashboards for security event monitoring

---

### SOAR & Security Automation
<div>
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/-Pytest-0A9EDC?&style=for-the-badge&logo=pytest&logoColor=white" />
    <img src="https://img.shields.io/badge/-GitHub_Actions-2088FF?&style=for-the-badge&logo=github-actions&logoColor=white" />
</div>

**Building automated detection and response pipelines to reduce alert fatigue:**
- Built ADTE (Autonomous Detection Triage Engine) — a deterministic, source-agnostic triage engine with pluggable SIEM adapters (Wazuh live, Sentinel mock), producing 0–100 risk and confidence scores with explainable per-signal verdicts and optional Claude-powered narrative summaries via the Anthropic SDK
- Engineered 5-signal weighted scoring: impossible travel (30pts), MFA fatigue (25pts), IP reputation (20pts), device novelty (15pts), and login hour anomaly (10pts) — with proportional weight redistribution when signals are unavailable
- Implemented a 6-layer safety gate system enforcing defense-in-depth before any automated action — default config blocks all execution; dry-run, kill switch, tenant allowlist, and action allowlist must all pass
- Designed deterministic routing policy that auto-closes known false positives and escalates high-fidelity alerts with enriched context attached
- Integrated multi-source threat intel enrichment (AbuseIPDB, VirusTotal, OTX) with parallel API calls (ThreadPoolExecutor), module-level per-IP cache, and private IP short-circuit
- Built a full 10-view Flask web UI (single-file React SPA) including a live alert queue with 300s server-side triage cache, verdict audit log (SQLite), analyst FP/TP feedback loop with FP auto-promotion to registry, and cross-view IP navigation
- Shipped alert router (Slack webhook with stdout fallback) and auto-ticket pipeline (Linear and Trello) for high/medium risk verdicts; MITRE ATT&CK + NIST 800-61 badges surfaced on all verdict views
- Conducted a structured security audit — all HIGH/MEDIUM/LOW findings remediated, including TLS verification, LLM prompt injection guard, request timeouts, and ZeroDivisionError guard
- Maintained 213 passing tests across 10 test files covering adapter logic, signal weight redistribution, geo/intel enrichment, policy engine, safety gates, LLM assist, feedback loop, MITRE mapping, and SQL injection via GitHub Actions CI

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
- Developing KQL queries for Azure Sentinel threat hunting and custom detection rules

---

### Scripting & Detection Engineering
<div>
    <img src="https://img.shields.io/badge/-Python-3776AB?&style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/-Bash-121011?&style=for-the-badge&logo=gnubash&logoColor=white" />
    <img src="https://img.shields.io/badge/-Sigma_Rules-FF6600?&style=for-the-badge&logoColor=white" />
</div>

**Building automation scripts and detection logic for security operations:**
- Writing Python scripts to automate IOC extraction and API lookups
- Integrating VirusTotal API for automated hash reputation checks
- Developing Sigma rules for cross-platform detection logic
- Building log parsing utilities for security event analysis
- Implementing detection-as-code workflows with version control

---

### Frameworks & Governance
<div>
    <img src="https://img.shields.io/badge/-NIST_CSF-802000?&style=for-the-badge&logo=gov.uk&logoColor=white" />
    <img src="https://img.shields.io/badge/-MITRE_ATT%26CK-ED1C24?&style=for-the-badge&logoColor=white" />
    <img src="https://img.shields.io/badge/-MITRE_ATLAS-1A1A2E?&style=for-the-badge&logoColor=white" />
</div>

**Applied security frameworks across detection engineering and AI security research:**
- Understood and applied the five NIST CSF core functions: Identify, Protect, Detect, Respond, Recover
- Used NIST CSF to guide internal security audits and align findings to control categories
- Created and evaluated policies and procedures around asset management and data handling
- Mapped detected activity to MITRE ATT&CK techniques for threat classification and detection coverage
- Applying MITRE ATLAS to research adversarial threats targeting AI and ML systems, including prompt injection and model evasion

---

## Certifications

<div>
    <img src="https://img.shields.io/badge/-CompTIA_Security%2B_-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" />
</div>

---

## Education

**Santa Barbara City College**
Data Science & Computer Science

---

## Currently Working On

- AI/ML security research within the MITRE ATLAS framework
- Finalizing remaining ADTE roadmap items: real Sentinel REST API integration, batch processing mode, KQL rule pack, and SOAR-ready JSON action output for open-source orchestration tools

---

<p align="center">
  <i>Open to Detection Engineering and AI/ML Security Research opportunities</i>
</p>
