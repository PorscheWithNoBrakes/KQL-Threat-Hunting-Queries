# 🔍 KQL Threat Hunting & Detection Library (Microsoft Entra ID)

![KQL](https://shields.io)
![Microsoft Entra ID](https://shields.io)
![MITRE ATT&CK](https://shields.io)

## 📌 Overview
A curated collection of production-style **Kusto Query Language (KQL)** threat hunting and scheduled detection queries targeting **Microsoft Entra ID** (`SigninLogs` and `AuditLogs`). Built to detect modern cloud identity attacks including password spraying, MFA push bombing, illicit OAuth consent grants, and privilege escalation.

---

## 🎯 Detection & Hunting Matrix

| Query | MITRE Tactic | Technique ID | Log Table |
| :--- | :--- | :--- | :--- |
| **[Password Spray Detection](./entra-id/01-password-spray-detection.kql)** | Credential Access | `T1110.003` | `SigninLogs` |
| **[MFA Fatigue / Push Bombing](./entra-id/02-mfa-fatigue-push-bombing.kql)** | Credential Access | `T1621` | `SigninLogs` |
| **[Impossible Travel Sign-In](./entra-id/03-impossible-travel-anomalous-signin.kql)** | Initial Access | `T1078.004` | `SigninLogs` |
| **[Legacy Authentication Bypass](./entra-id/04-legacy-authentication-bypass.kql)** | Defense Evasion / Initial Access | `T1078` | `SigninLogs` |
| **[Privileged Directory Role Assignment](./entra-id/05-privileged-role-assignment.kql)** | Privilege Escalation | `T1098.003` | `AuditLogs` |
| **[Illicit OAuth Consent Grant](./entra-id/06-illicit-consent-grant-oauth.kql)** | Lateral Movement / Credential Access | `T1550.001` | `AuditLogs` |
| **[Service Principal Credential Addition](./entra-id/07-service-principal-credential-addition.kql)** | Persistence | `T1098.001` | `AuditLogs` |
| **[Device Code Phishing Sign-In](./entra-id/08-device-code-phishing-signin.kql)** | Credential Access | `T1528` | `SigninLogs` |

---

## 🔗 Related Project
* **[🛡️ Microsoft Sentinel Cloud SOC & Detection Engineering Lab](https://github.com)** — Full end-to-end SIEM/SOAR lab deployment, live adversary simulations, and automated incident triage.
