## Hi, I'm Felipe 👋

**SOC Analyst / Blue Team** — moving into security after 5 years in IT infrastructure (help desk → IT Coordinator).

I attack my own Active Directory lab, write detections, test them against the real attack and document every investigation, including what didn't work.

### 🔎 Featured: [SOC-HOMELAB](https://github.com/Felipezucoloto/SOC-HOMELAB)

- **16** custom Wazuh rules and **10** Sigma rules (converted to Splunk), mapped to MITRE ATT&CK
- **10** documented investigations: brute force → successful logon, Kerberoasting, persistence (scheduled task, service, Run key), log clearing, Defender tampering, account added to Domain Admins

A few cases:

| Case | What I found |
|---|---|
| [Kerberoasting](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/kerberoasting) | The classic RC4 detection never fired (DC logged AES while the attacker got an RC4 hash). A honeypot SPN account caught it at level 14 |
| [Windows / AD Brute Force](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/windows-ad-brute-force) | 30 failed logons, then a successful one from the same source 38 seconds later: likely compromised credential |
| [Registry Run Key Persistence](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/run-key-persistence) | Hidden PowerShell in a fake "OneDriveUpdate" Run key, detected at level 13 after fixing the Sysmon config |

### 🧰 Stack

Wazuh · Sigma · Splunk SPL · Microsoft Defender · Entra ID · Active Directory · Sysmon · PowerShell · Kali Linux · Impacket

### 🎓 Certifications

CompTIA Security+ · Microsoft SC-900 · ISC2 CC · Postgraduate degree in Information Security

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/felipezucoloto/)
