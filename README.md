# Lab 6: Scanning

**Individual Lab Report | Chapter 3, Week 5–6: Reconnaissance, Footprinting & Scanning**

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Class / Group** | L01-B03 |
| **Student ID** | 52215226113 |

This lab is split into three parts, each documented in its own folder:

- **[Lab A — Nmap Scanning Report](labA/README.md):** scanning a local test server and an authorised external target (`scanme.nmap.org`) with Nmap, comparing scan types (`-sT`, `-sV`, `-v`, `-O`) and port ranges.
- **[Lab B — Metasploit Port Scanning Report](labB/README.md):** repeating the scan of `scanme.nmap.org` using Metasploit's `auxiliary/scanner/portscan/syn` module and comparing the results against Lab A's Nmap findings.
- **[Lab C — Nessus Scan & Packet Capture Review](labC/README.md):** reviewing a supplied Nessus scan result (`Network_Scan.nessus`) of a Metasploitable2 host, and analysing two packet captures in Wireshark (a clean ICMP baseline, and a capture containing a plaintext chat session plus a full cleartext FTP transfer).

Each part's write-up includes the commands run, the evidence (embedded screenshots under that part's own `evidence/` folder), and an explanation/interpretation of the results rather than raw output alone.
