## Hi, I'm Felipe 👋

**Infra & Security / Blue Team** — 5 years in IT infrastructure (help desk → IT Coordinator): Windows Server, Active Directory, Microsoft 365 and Entra ID. Now building and testing detections for the same environments I administer.

I attack my own Active Directory lab, write detections, test them against the real attack and document every investigation, including what didn't work.

### 🔎 Featured: [SOC-HOMELAB](https://github.com/Felipezucoloto/SOC-HOMELAB)

- **16** custom Wazuh rules and **10** Sigma rules (converted to Splunk), mapped to MITRE ATT&CK
- **12** documented investigations: brute force → successful logon, password spraying, Kerberoasting, Pass-the-Hash, persistence (scheduled task, service, Run key), log clearing, Defender tampering, account added to Domain Admins

A few cases:

| Case | What I found |
|---|---|
| [Kerberoasting](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/kerberoasting) | The classic RC4 detection never fired (DC logged AES while the attacker got an RC4 hash). A honeypot SPN account caught it at level 14 |
| [Windows / AD Brute Force](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/windows-ad-brute-force) | 30 failed logons, then a successful one from the same source 38 seconds later: likely compromised credential |
| [Password Spraying](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/password-spraying) | One password against 6 accounts stayed under the native volume rule; a correlation rule by source IP caught it, and the spray found a reused weak password |
| [Registry Run Key Persistence](https://github.com/Felipezucoloto/SOC-HOMELAB/tree/main/investigations/run-key-persistence) | Hidden PowerShell in a fake "OneDriveUpdate" Run key, detected at level 13 after fixing the Sysmon config |

### 🧰 Stack

Wazuh · Sigma · Splunk SPL · Microsoft Defender · Entra ID · Active Directory · Sysmon · PowerShell · Kali Linux · Impacket

### 🎓 Certifications

CompTIA Security+ · Microsoft SC-900 · ISC2 CC · Postgraduate degree in Information Security

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/felipezucoloto/)
