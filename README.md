# My Resume

**Akpoga Dickson Ojama**

**Cybersecurity Analyst | SOC Analyst | Lisbon, Portugal**

(+351) 928 211 896 | ojamadickson@gmail.com

[LinkedIn](https://www.linkedin.com/in/ojama-d-28a13814a) | [GitHub](https://github.com/ojamadickson-creator) | [YouTube Demo](https://www.youtube.com/watch?v=wYPfKIGx95Y)

***

## About Me

I am a SOC analyst who learned by building things and breaking them. My background is not in a traditional security pipeline. I started in customer support and logistics, where I developed the habit of spotting patterns in chaotic data streams. That same instinct now drives how I approach threat detection.

Over the past year I built four projects that cover the full spectrum of security operations. The most recent is a purple team SMB brute force detection lab where I architected a segmented VirtualBox network with OPNsense as a perimeter firewall, a Windows Server 2016 Domain Controller as the target, and REMnux as the attack platform. I simulated a live adversarial campaign using Hydra, generated 99 failed logins and one successful compromise in about two seconds, then built a real time Splunk dashboard with threshold based alerting and cross source correlation between OPNsense syslog and Windows EventCode 4625 and 4624. The project taught me more from the silence than the attack. When Hydra first ran and nothing showed up in Splunk, I had to trace the failure through misconfigured TCP input ports, a missing Windows TA on Linux Splunk, Ubuntu firewall blocking syslog ingestion, and VirtualBox NAT quirks that masked the true source IP. I mapped the full kill chain to MITRE ATT&CK T1110, T1078, and T1021.002.

Before that I analyzed 11,562 packets in Wireshark to isolate 411 C2 beacon packets from the STRRAT malware family, decoding Base64 encoded victim window titles and system profiling data sent to a hardcoded Lithuanian IP. I used NetworkMiner for first pass triage, pulled Kerberos AS REP hashes for a compromised user, then built 7 Sigma detection rules and 6 YARA rules. I documented 18 IOCs in STIX 2.1 and MISP format with MITRE ATT&CK mapping across 9 techniques.

On the defensive operations side, I completed a Network Perimeter Breach Investigation through TryHackMe where I analyzed 2,485 security events using Linux CLI and Splunk SPL. I identified Metasploit activity on port 4444, a VPN brute force campaign with 118 failed logins, and C2 beaconing with 80 beacons over 20 days. I built 5 Splunk detection rules, mapped findings to 14 MITRE ATT&CK techniques, and authored a 45 page incident response report.

I also triaged 36 alerts in a CEO phishing attack simulation, tracing the full kill chain from initial phishing email through PowerView and PowerUp enumeration to Robocopy data exfiltration. Using the Five Ws methodology I achieved 100% true positive detection and 71% false positive dismissal across all alerts, delivering a CRITICAL incident report with full IOC mapping.

My certification foundation includes CompTIA Security+, Network+, A+, CSIS, and CIOS, plus IBM Cybersecurity Fundamentals and a TryHackMe Jr Penetration Tester certificate. I am currently working toward CySA+. These certifications gave me structured knowledge in network architecture, secure protocols, risk management, cryptography, identity and access control, and vulnerability assessment. But the real learning came from the labs. I do not just want to respond to alerts. I want to build the detection pipelines that catch threats before they spread. I am actively seeking SOC analyst and detection engineering roles in Portugal and across Europe.

***

## Certifications

**CompTIA Security+**  
Issuer: CompTIA  
Verify: [Credly Badge](https://www.credly.com/badges/1ebf4041-f4b2-4075-b608-bb4676b5bbba/linked_in_profile)

**CompTIA Network+**  
Issuer: CompTIA  
Verify: [Credly Badge](https://www.credly.com/badges/2b6eca48-8334-4dab-854a-81d059e929f5/linked_in_profile)

**CompTIA A+**  
Issuer: CompTIA  
Verify: [Credly Badge](https://www.credly.com/badges/1090519b-64b6-43cc-b06d-50a8b468865b/linked_in_profile)

**CompTIA Secure Infrastructure Specialist (CSIS)**  
Issuer: CompTIA  
Verify: [Credly Badge](https://www.credly.com/badges/3bce1fbe-2f12-48ad-93b1-ebbcb46d48c1/linked_in_profile)

**CompTIA IT Operations Specialist (CIOS)**  
Issuer: CompTIA  
Verify: [Credly Badge](https://www.credly.com/badges/127adfdb-f2c4-4bc7-83ef-e031e0c1eba2/linked_in_profile)

**CySA+**  
Issuer: CompTIA  
Status: In Progress

**Jr Penetration Tester**  
Issuer: TryHackMe  
Verify: [Certificate](https://tryhackme.com/certificate/THM-YDN6IXFNPE)

**Cybersecurity Fundamentals**  
Issuer: IBM  
Verify: [Credly Badge](https://www.credly.com/badges/e12083ea-741e-4433-a9e0-5d42c4b0c7b6/linked_in_profile)

**Excel Fundamentals for Data Analysis**  
Issuer: Coursera  
Verify: [Certificate](https://www.coursera.org/account/accomplishments/certificate/SQJR886LFSTA)

**Introduction to Splunk**  
Issuer: Splunk  
Verify: [Course Details](https://drive.google.com/file/d/1fKwquHGxTn96YEoRPeyVmno-wCEHzf99/view)

**Cybersecurity & SOC Analyst Level 1 Virtual Internship**  
Issuer: Tech Made Simple  
Verify: [Certificate](https://techmadesimple.net/certificate/c205fbcd-8396-40e9-b32d-e83faa52f051)

***

## Technical Skills

**SOC & Detection:** Splunk SPL, SIEM correlation, log analysis, MITRE ATT&CK, incident triage, IOC documentation, phishing investigation, dashboard building, alerting creation, ANY.RUN, VirusTotal

**Network Forensics:** Wireshark, NetworkMiner, tcpdump, capinfos, display filters, stream analysis

**Network Security:** Nmap, IDS/IPS, firewall analysis, Active Directory, SPF/DKIM/DMARC, OPNsense

**Threat Intel:** Sigma rules, YARA rules, STIX 2.1, MISP, AbuseIPDB, CyberChef

**Adversarial Simulation:** Hydra, password spray campaigns, brute force detection, purple team methodology

**Frameworks:** MITRE ATT&CK, NIST SP 800-53/61, Unified Kill Chain, Pyramid of Pain, GDPR, ISO 27001

**Infrastructure:** Windows, macOS, Linux (Bash), Python, ServiceNow, JIRA, VirtualBox

**Investigation:** Phishing analysis, ANY.RUN, VirusTotal, malware traffic analysis, protocol decode

***

## Projects

### 1. SMB Brute Force Detection Lab
**Purple Team Project | VirtualBox · OPNsense · Splunk Enterprise · Windows Server 2016 · REMnux · Hydra**

[GitHub Repository](https://github.com/ojamadickson-creator/purple-team-smb-detection-lab/tree/main) | [YouTube Demo](https://www.youtube.com/watch?v=wYPfKIGx95Y)

Architected a segmented virtual network with OPNsense perimeter firewall, forcing attacker traffic to cross a realistic enterprise boundary before reaching a Windows Domain Controller.

Simulated a live adversarial campaign using Hydra on REMnux, executing a 100 entry password spray over SMB/445 that generated 99 failed logins and one successful account compromise in approximately two seconds.

Engineered four production ready SPL queries including threshold based alerting, timechart burst visualization, and cross source correlation between OPNsense syslog and Windows EventCode 4625/4624.

Built a real time Splunk dashboard with three panels that answer the core SOC questions: is an attack happening, what is the pattern, and did they succeed.

Troubleshooted silent detection failures end to end: misconfigured TCP input ports, missing Windows TA on Linux Splunk, Ubuntu firewall blocking syslog ingestion, and VirtualBox host only NAT quirks that obfuscated true source IP attribution.

Mapped the full kill chain to MITRE ATT&CK: T1110 (Brute Force), T1078 (Valid Accounts), and T1021.002 (SMB/Windows Admin Shares).

***

### 2. STRRAT Malicious PCAP Traffic Analysis
**Independent Project | Jun 2026**

[GitHub Repository](https://github.com/ojamadickson-creator/strrat-pcap-forensics)

Analyzed 11,562 packets in Wireshark, isolating 411 C2 beacon packets to a hardcoded Lithuanian IP (141.98.10.79:12132). Decoded the full STRRAT protocol including Base64 encoded victim window titles and system profiling data.

Used NetworkMiner for first pass triage, pulling host intelligence, DNS red flags, carved files, and Kerberos AS-REP hashes for compromised user 'ccollier', then cross checked everything in Wireshark.

Built 7 Sigma detection rules and 6 YARA rules. Documented 18 IOCs in STIX 2.1/MISP format with full MITRE ATT&CK mapping across 9 techniques.

***

### 3. Network Perimeter Breach Investigation
**TryHackMe | 2026**

[GitHub Portfolio](https://github.com/ojamadickson-creator/SOC-Analyst-Professional-Portfolio)

**Tools:** Splunk, Linux CLI

Analyzed 2,485 security events with Linux CLI and Splunk SPL. Identified Metasploit activity (port 4444), VPN brute force (118 failed logins), and C2 beaconing (80 beacons over 20 days).

Built 5 Splunk detection rules, mapped findings to 14 MITRE ATT&CK techniques, and authored a 45 page incident response report.

***

### 4. SOC Alert Triage — CEO Phishing Attack
**TryHackMe | 2026**

[GitHub Portfolio](https://github.com/ojamadickson-creator/SOC-Analyst-Portfolio)

Triaged 36 alerts to trace a full kill chain from phishing to data exfiltration. Tools: Splunk, ANY.RUN, VirusTotal.

Achieved 100% true positive detection and 71% false positive dismissal across 36 alerts using the Five Ws methodology.

Traced the attack chain from phishing email through PowerView/PowerUp to Robocopy exfiltration. Delivered a CRITICAL incident report with IOCs mapped to MITRE ATT&CK.

***

## Education

**IU International University of Applied Sciences**  
B.Sc. Cybersecurity | Fifth Semester (Paused)

***

## Professional Experience

**Teleperformance Portugal** | Customer Support Representative | Lisbon, Portugal | Apr 2025 to May 2026

Handled inbound email, chat, and phone calls for global tech clients, hitting SLA targets while catching fraud and social engineering attempts. Processed sensitive customer data under GDPR. Developed a good eye for spotting suspicious account activity and credential stuffing patterns.

**Postal Box Logistics Inc** | Dispatcher & Client Liaison | Aurora, CO (Remote) | Jun 2022 to Jan 2025

Managed dispatch operations and client communications remotely, coordinating logistics workflows across time zones.

***

## Languages

English: Native/Fluent

Portuguese: Conversational (A2)

***

## Contact

Feel free to reach out via [LinkedIn](https://www.linkedin.com/in/ojama-d-28a13814a) or email at ojamadickson@gmail.com.

I am actively seeking SOC analyst and detection engineering roles in Portugal and across Europe.
