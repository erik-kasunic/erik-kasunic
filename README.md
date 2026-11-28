```text
██████╗ ██╗     ██╗   ██╗███████╗       ████████╗███████╗ █████╗ ███╗   ███╗
██╔══██╗██║     ██║   ██║██╔════╝       ╚══██╔══╝██╔════╝██╔══██╗████╗ ████║
██████╔╝██║     ██║   ██║█████╗            ██║   █████╗  ███████║██╔████╔██║
██╔══██╗██║     ██║   ██║██╔══╝            ██║   ██╔══╝  ██╔══██║██║╚██╔╝██║
██████╔╝███████╗╚██████╔╝███████╗          ██║   ███████╗██║  ██║██║ ╚═╝ ██║
╚═════╝ ╚══════╝ ╚═════╝ ╚══════╝          ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝
```

**Cybersecurity student @ IT-Högskolan (ITHS)**

**Blue team · Detection engineering · Incident response**

Building a home SOC lab and publishing the tools I build along the way.

## Now

- Building a detection lab: Wazuh SIEM, Linux/Windows endpoints and a Raspberry Pi attack box to generate real attack traffic
- Writing Python tools for log analysis, network monitoring and threat-intel enrichment
- Next: red team fundamentals

## Projects

**Course projects.** Built alongside my ITHS courses, on my own initiative. Each one runs in my homelab and builds on the one before.

| Project | Course | Team | What it does | Stack | Status |
|---|---|---|---|---|---|
| `logsentry` | Operating systems: Linux & Windows | Blue | Detects brute force, new accounts and file changes in Linux and Windows logs | Python, PowerShell, Sigma, MITRE ATT&CK | Planned |
| `pysec-toolkit` | Python | Blue | Port scanner, password checker and hash tool in one tested CLI | Python, pytest, GitHub Actions | Planned |
| `packetwatch` | Networking | Blue | Packet sniffer and lightweight IDS, running on a VM or laptop for now (Raspberry Pi sensor later) | Python, Scapy, Wireshark | Planned |
| `wazuh-lab` | Virtualization & cloud | Blue | Wazuh SIEM with custom detection rules, deployed with Infrastructure as Code | Docker, Terraform, Wazuh | Planned |
| `cryptvault` | Cryptology | Blue | File encryption with AES-256-GCM and Argon2id, with a documented threat model | Python, cryptography | Planned |
| `phishscope` | Malware analysis | Blue | Analyzes phishing emails, extracts IOCs and enriches them with threat intel | Python, VirusTotal API, YARA | Planned |
| `threatpulse` | Threat intelligence | Blue | Tracks new CVEs and CISA KEV, matches them to my lab and writes a digest | Python, NVD API, CISA KEV | Planned |
| `timeline-forge` | Digital forensics | Blue | Builds forensic timelines from lab logs with chain-of-custody hashing | Python, Plaso, Timesketch | Planned |
| `ir-playbooks` | Incident response | Purple | Simulated attack from a Raspberry Pi against the lab (Atomic Red Team, Kali), detection and full incident report following NIST 800-61 | Atomic Red Team, Kali, Sigma, Wazuh | Planned |

**Other projects**, mostly built for fun and out of curiosity.

| Project | Course | Team | What it does | Stack | Status |
|---|---|---|---|---|---|
| `homelab` | Personal | Purple | My SOC lab: architecture, configs and write-ups | VMware, Raspberry Pi, Linux, Windows | Planned |
| Red team track | Personal | Red | `webscan`, a web vulnerability scanner for lab targets, run from a Raspberry Pi attack box, then eJPT or PNPT | Python, Kali, OWASP Top 10 | Planned |
| [SentinelGrid](https://github.com/erik-kasunic/sentinelgrid) | Personal | Blue | SOC investigation platform: enriches IPs, domains and hashes from free threat-intel sources and scores the risk | TypeScript, React, Supabase, Groq | In progress |
| [ARTEX Pentest Lab](https://github.com/erik-kasunic/artex-pentest-lab) | Personal | Red | Testing AI-driven pentest tooling (ARTEX) with a local LLM in an isolated lab | Local LLM, isolated lab | In progress |

## Team roles

**Blue team:** defends systems through detection, monitoring and incident response.  
**Red team:** simulates real attacks to test how well the defenses hold.  
**Purple team:** blue and red work together, so every simulated attack leads to a better detection.

## Skills

**Blue team:** log analysis, SIEM (Wazuh), IDS, threat intel, incident response  
**Languages:** Python, Bash, PowerShell  
**Platforms:** Linux, Windows, VMware, Docker, Raspberry Pi  
**Networking:** TCP/IP, Wireshark, Scapy

## Background

Hands-on studies in Linux, Windows Server, networking and security analysis at IT-Högskolan, with a background as acting team leader at Posti Group. Looking for an internship (LIA) from fall 2027.

## Contact

[Email](mailto:github-email.basis505@passinbox.com) · [Signal](https://signal.me/#eu/utqGd3nG5QUy5on0gCZInt95RSEIC441XEbaK7tFIXCt9942AFhAIbch_OLYNOz-)
