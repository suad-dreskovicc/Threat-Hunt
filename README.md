# 🔥 Operation IRONSPINE: Threat Hunt & Supply Chain Investigation

> 🕵️ **Mission:** Investigate a suspected LiteLLM supply-chain attack, uncover suspicious activity, trace the attack chain, and determine the potential impact across a corporate Linux environment.

## 🚨 The Incident

Something wasn't right at NovaBridge Analytics.

On October 24, 2026, the production application server (`nb-app01`) experienced an unusual CPU and memory spike during application startup. Shortly afterward, analysts identified an unexpected outbound network connection and a suspicious Python subprocess.

Was this really just a routine deployment issue, or was something more dangerous happening behind the scenes?

The investigation centered on a publicly reported LiteLLM PyPI supply-chain compromise involving versions **1.82.7 and 1.82.8**.

My mission was to follow the evidence, reconstruct the potential attack chain, and determine whether the environment had been compromised.

## 🎯 Investigation Objectives

- 🔍 Identify the initial point of compromise through CI/CD and package audit logs.
- 🐍 Investigate suspicious Python subprocess execution.
- 🌐 Identify unauthorized or unexpected outbound network connections.
- 🔗 Trace potential lateral movement across the Linux environment.
- 📤 Investigate possible data exfiltration.
- 🗄️ Examine PostgreSQL audit logs for suspicious database activity.
- 🛡️ Determine the potential blast radius and overall security impact.

## 🖥️ Environment Under Investigation

**Workspace:** `LAW-HuntPractice`

**Investigation Window:** October 24, 2026 | 14:00–16:00 UTC

| Host | Role | IP Address |
|---|---|---|
| nb-cicd01 | CI/CD Runner | 10.7.0.10 |
| nb-app01 | Production App Server | 10.7.0.20 |
| nb-db01 | PostgreSQL Database | 10.7.0.30 |

## 🔎 Telemetry & Evidence Sources

The investigation involved correlating multiple data sources to reconstruct suspicious activity.

- `DeviceProcessEvents_CL` – Process execution
- `DeviceNetworkEvents_CL` – Network connections
- `DeviceFileEvents_CL` – File activity
- `DeviceLogonEvents_CL` – Authentication events
- `CICDPipeline_CL` – CI/CD pipeline activity
- `PackageAudit_CL` – Python package installation and auditing
- `Syslog` – Linux and PostgreSQL audit activity

## 🧰 Tools & Technologies

- 🛡️ Microsoft Defender
- 📊 Microsoft Sentinel
- 💻 Kusto Query Language (KQL)
- 🐧 Linux Security & Log Analysis
- 🔐 CI/CD Security Investigation
- 🐍 Python Package Analysis
- 🗄️ PostgreSQL Audit Logs
- 🎯 MITRE ATT&CK Framework

## 🧠 What I Practiced

Throughout this hunt, I worked on developing practical SOC analyst skills:

- Threat hunting using KQL queries.
- Investigating suspicious process behavior.
- Identifying anomalous network communications.
- Correlating events across multiple endpoints.
- Analyzing software supply-chain attack techniques.
- Investigating potential credential theft and data exfiltration.
- Reconstructing an attack timeline using security telemetry.
- Validating security hypotheses using evidence rather than assumptions.

## 🏁 Mission Objective: Reconstruct the Attack

The ultimate goal was to connect the dots:

**CI/CD Pipeline → Malicious Package → Python Execution → Network Activity → Potential Exfiltration → Database Investigation**

Every event matters. Every query tells part of the story.

The investigation demonstrates how a SOC analyst can use endpoint, network, package, and system telemetry to identify suspicious behavior and assess a potential enterprise-wide compromise.

# Flag 1 - Which CI/CD pipeline job triggered the package update that brought the compromised dependency onto nb-cicd01?
<img width="1902" height="905" alt="Screenshot 2026-11-27 234840_edited" src="https://github.com/user-attachments/assets/8f68c52b-e282-4a95-a6ba-012624c97ca0" />

# Overview
The weekly-dependency-update job on nb-cicd01 triggered the package update. CICDPipeline_CL records the job's first step (checkout) at 14:15:00 UTC and its pip-install step at 14:15:22 UTC. The job runs pip install with upgrade flags, pulling the newest available version of each dependency from PyPI without human review.

# Flag 2 -What package was upgraded, and what were the previous and new version numbers?
# <img width="1902" height="903" alt="Screenshot 2026-11-27 234840_edited" src="https://github.com/user-attachments/assets/c64b85ff-7a39-41d5-a451-24c981552fcc" />

# Overview
PackageAudit_CL records the upgrade from version 1.82.6 (the last clean version) to version 1.82.8 (the backdoored version published by TeamPCP). The install completed at 14:15:25 UTC on nb-cicd01.

# Flag 3 - How much time elapsed between the pipeline's pip-install step and the litellm install record in PackageAudit_CL?

<img width="1905" height="902" alt="Screenshot 2026-11-27 234840_edited" src="https://github.com/user-attachments/assets/ae74060a-f006-4be2-af02-af91139ac0e8" />

<img width="1905" height="903" alt="Screenshot 2026-11-18 215025_edited" src="https://github.com/user-attachments/assets/62bb0807-1f4b-443c-abed-6ec493bf45e8" />

# Overview
The job's first step (checkout) ran at 14:15:00 and the pip-install step was logged at 14:15:22; the package install event was recorded at 14:15:25, a gap of approximately 3 seconds from the pip-install step. No human review gate existed between job initiation and package installation. The pipeline trusted the registry, downloaded the newest version, and installed it automatically.

The nearly instantaneous gap confirms this was a fully automated process. The supply chain attack's success depends on this automation: the attacker publishes a malicious version, and the victim's pipeline pulls it without inspection.





## 📌 Final Assessment

This hands-on threat-hunting exercise strengthened my practical experience with Microsoft security tools, KQL, Linux telemetry, and incident investigation.

The focus was not simply finding suspicious activity, but understanding how the activity connected, what evidence supported the findings, and what remained unknown.

**⚠️ Note:** This is a simulated threat-hunting environment. Final compromise and exfiltration conclusions must be based on verified investigation results.

---

### 👨‍💻 Analyst Profile

Aspiring SOC Analyst | Cybersecurity Portfolio

*Learning by investigating. Improving through hands-on threat hunting. Building practical cybersecurity skills one investigation at a time.* 🔐
