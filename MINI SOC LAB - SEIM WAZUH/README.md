# 🛡️ Mini SOC Lab — Wazuh + Kali Linux + Ubuntu


## 👤 Project Author

**Awais Khan**

**Focus:** Cybersecurity / SOC / Blue Team / Security Monitoring

> **Hands-on Security Operations Center project** demonstrating reconnaissance, attack simulation, endpoint telemetry, SIEM investigation, and evidence-based detection.

<p align="center">
  <img src="architecture/architecture.png" alt="Mini SOC Architecture" width="850">
</p>

---

## 🎯 What I Built

I designed an isolated SOC lab that simulates a simple real-world defensive workflow:

```text
┌──────────────────┐       Attack / Recon       ┌────────────────────────┐
│   Kali Linux     │ ─────────────────────────> │  SOC-Victim-Ubuntu     │
│   ATTACKER       │                            │  MONITORED ENDPOINT    │
└──────────────────┘                            └───────────┬────────────┘
                                                           │
                                                     Logs / Telemetry
                                                           │
                                                           ▼
                                                ┌──────────────────────┐
                                                │   Wazuh SIEM         │
                                                │ Detection & Hunting  │
                                                └──────────────────────┘
```

### Lab Roles

| System | Role | Address |
|---|---|---|
| 🟥 Kali Linux | Attacker / Reconnaissance | `192.168.56.101` |
| 🟨 SOC-Victim-Ubuntu | Monitored endpoint | `192.168.56.107` |
| 🟦 Ubuntu + Wazuh | SIEM / Security monitoring | `192.168.56.104` |

---

# 🔎 Project at a Glance

| Area | Demonstration |
|---|---|
| SIEM | Wazuh |
| Attacker | Kali Linux |
| Endpoint | Ubuntu 24.04 LTS |
| Recon | Nmap service/version scan |
| Authentication attack | Controlled SSH failed-login activity |
| Endpoint telemetry | OpenSSH / PAM logs |
| Detection | Wazuh Rule **5710** |
| Investigation | Wazuh Threat Hunting / Events |
| Documentation | Screenshots + incident reports + PDF |

---

# 🧠 SOC Workflow Demonstrated

```text
1. Build isolated lab
        ↓
2. Deploy Wazuh
        ↓
3. Onboard Ubuntu endpoint
        ↓
4. Generate controlled attack traffic
        ↓
5. Collect endpoint telemetry
        ↓
6. Investigate events in Wazuh
        ↓
7. Validate detection
        ↓
8. Document evidence & findings
```

This is the important part of the project: **the attack is only the beginning.**

The SOC workflow is:

> **Attack → Telemetry → SIEM → Detection → Investigation → Evidence → Improvement**

---

# 📸 Proof of Work

## 1️⃣ Wazuh Endpoint Successfully Onboarded

The Ubuntu victim is registered with the Wazuh manager and appears as an **Active** endpoint.

<p align="center">
  <img src="screenshots/image12.png" alt="Wazuh endpoint inventory" width="900">
</p>

**What this demonstrates**

- Wazuh Agent deployment
- Endpoint registration
- Agent health/status
- Ubuntu endpoint visibility inside the SIEM

---

## 2️⃣ Reconnaissance — Nmap

From Kali Linux, I performed a controlled service/version scan against the monitored Ubuntu endpoint.

<p align="center">
  <img src="screenshots/image13.png" alt="Nmap reconnaissance from Kali" width="900">
</p>

### Key observation

```text
Target: 192.168.56.107
Port:   22/tcp
Service: SSH
Version: OpenSSH 9.6p1 Ubuntu
```

**SOC interpretation:** this represents the reconnaissance/service-discovery phase of an attack workflow.

---

## 3️⃣ SSH Authentication Attack Simulation

Controlled failed SSH authentication activity was generated from the Kali lab machine against the Ubuntu endpoint.

The victim's SSH/PAM logs recorded repeated authentication failures and invalid-user attempts.

<p align="center">
  <img src="screenshots/image18.png" alt="SSH authentication logs" width="900">
</p>

### Evidence visible in the logs

- Failed password attempts
- Invalid user activity
- Source IP from the lab attacker
- SSH/PAM authentication events
- Multiple attempts over a short period

---

## 4️⃣ SIEM Investigation — Wazuh

The resulting endpoint telemetry was investigated inside Wazuh Threat Hunting / Events.

<p align="center">
  <img src="screenshots/image16.png" alt="Wazuh Threat Hunting" width="900">
</p>

The investigation moved from raw endpoint activity to SIEM-level security events.

---

## 5️⃣ Detection Evidence — Wazuh Rule 5710

The captured evidence confirms Wazuh Rule **5710** for invalid SSH-user activity.

<p align="center">
  <img src="screenshots/image20.png" alt="Wazuh detection event" width="900">
</p>

### Analyst conclusion

The attack simulation produced observable endpoint telemetry, and Wazuh successfully surfaced the relevant authentication activity as a security event.

---

# 🚨 Incident Summary

## SOC-001 — SSH Authentication Attack

**Attacker:** Kali Linux  
**Source:** `192.168.56.101`  
**Target:** `192.168.56.107`  
**Service:** SSH / TCP 22  
**Detection:** Wazuh Rule `5710`  
**Status:** ✅ Detected and investigated

The endpoint logs provide the strongest evidence because they show the authentication activity from the attacker's IP and the failed/invalid login attempts.

📄 [Read the full incident report](incident-reports/SOC-001-SSH-Authentication-Attack.md)

---

## SOC-002 — Nmap Reconnaissance

**Attacker:** Kali Linux  
**Target:** `192.168.56.107`  
**Technique:** Nmap service/version discovery  
**Status:** ✅ Demonstrated and documented

The scan identified SSH as an exposed service on TCP/22.

📄 [Read the reconnaissance report](incident-reports/SOC-002-Nmap-Reconnaissance.md)

---

# 🧪 Detection Engineering Notes

A professional SOC project should distinguish between:

- **Observed**
- **Confirmed**
- **Not confirmed**
- **Recommended follow-up**

### Current evidence

| Detection | Result |
|---|---|
| Invalid SSH-user activity / Rule 5710 | ✅ Confirmed |
| Rule 5712 brute-force correlation | ⚠️ Not confirmed in captured evidence |
| Malware execution | ⚠️ Not evidenced in captured screenshots |
| Nmap-specific Wazuh alert | ⚠️ Not confirmed in captured evidence |

> **Why this matters:** I am intentionally not claiming alerts that were not actually captured. This keeps the project technically defensible during a recruiter or technical interview.

---

# 🗂️ Repository Structure

```text
mini-soc-wazuh/
│
├── README.md                         ← You are here
│
├── architecture/
│   └── architecture.png              ← Lab architecture
│
├── screenshots/                      ← Full evidence set
│   ├── image1.png
│   ├── image2.png
│   └── ...
│
├── docs/
│   └── Mini-SOC-Wazuh-Project-Report.pdf
│
├── incident-reports/
│   ├── SOC-001-SSH-Authentication-Attack.md
│   └── SOC-002-Nmap-Reconnaissance.md
│
├── detection-rules/
│   └── README.md
│
└── LINKEDIN_POST.md
```

---

# 🛠️ Technologies & Skills

### Security Tools
- **Wazuh SIEM**
- **Kali Linux**
- **Nmap**
- **OpenSSH**
- **Linux PAM / authentication logs**

### SOC Skills Demonstrated
- SIEM deployment
- Endpoint onboarding
- Security telemetry collection
- Reconnaissance analysis
- Authentication attack investigation
- Event correlation
- Detection validation
- Incident documentation
- Evidence preservation
- Detection-gap identification

---

# 📊 What a SOC Analyst Can Learn From This Lab

This lab demonstrates the basic defensive lifecycle:

### 🔴 Attack

Generate controlled security activity from Kali.

### 🟡 Telemetry

The Ubuntu endpoint records the activity through SSH/PAM logs.

### 🔵 Detection

Wazuh ingests the telemetry and applies detection rules.

### 🟢 Investigation

The analyst investigates timestamps, source IPs, usernames and rule IDs.

### ⚪ Documentation

The analyst records what happened, what was detected, and what remains unconfirmed.

---

# 📑 Full Technical Report

For the complete step-by-step evidence package:

👉 **[Open the Mini SOC Project Report](docs/Mini-SOC-Wazuh-Project-Report.pdf)**

The report contains the complete screenshot evidence and explanations.

---

# ⚠️ Lab Scope

This project was performed in an isolated lab environment.

The attack simulations were directed only at intentionally configured lab systems owned/controlled for testing.

No public or third-party systems were targeted.

---

# 🚀 Future Improvements

Possible next iterations:

- Add a custom Wazuh correlation rule for repeated SSH failures
- Build a dedicated SOC dashboard for SSH attacks
- Add File Integrity Monitoring (FIM) investigation
- Add a harmless malware-simulation/test-artifact scenario
- Map detections to MITRE ATT&CK techniques
- Add alert triage severity and analyst recommendations
- Create a small incident-response playbook

---
 
# 👨‍💻 Project Outcome

> **Builting functional mini SOC where controlled attack activity generated endpoint telemetry, Wazuh collected and detected the activity, and the evidence was investigated and documented like a real SOC workflow.**

---

### ⭐ If this project helped demonstrate practical SOC skills, feel free to star the repository.
