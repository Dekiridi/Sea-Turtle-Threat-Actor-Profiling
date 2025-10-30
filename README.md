# Sea Turtle Threat Actor Investigation & Profiling (October 2025)

## Overview
This repository contains the technical report and supporting materials from a threat actor investigation and profiling exercise targeting the **Sea Turtle** APT group (MITRE Group G1041). Conducted by a national CERT threat intelligence team in October 2025, the investigation analyzed MISP feeds to collect indicators of compromise (IOCs), map Sea Turtle’s tactics, techniques and procedures (TTPs), and develop recommendations to defend against DNS hijacking and credential theft.

## Assignment & Objectives
Our team was assigned to profile the Sea Turtle threat group as part of a larger task to investigate multiple suspected APT groups targeting European critical infrastructure. Objectives included:
- Search and collect MISP tags, events and attributes linked to Sea Turtle, focusing on IP addresses, domains, and malware hashes.
- Analyze and report on IOCs, highlighting the group’s attack infrastructure (e.g., C2 servers, malicious nameservers) and correlations with other events.
- Build a threat actor profile summarizing aliases, origins, motivations, and common TTPs.

## Methodology
1. **IOC Collection:** Queried MISP for Sea Turtle tags and events, extracting IP addresses, hostnames and DNS records. Used VirusTotal and ThreatFox to enrich and validate IOCs.
2. **Infrastructure Analysis:** Categorized IP addresses and domains to determine operational nodes and malicious nameservers controlled by Sea Turtle (e.g., 185.64.105.100, 178.17.167.51, 48.32.100.62; ns@rotdnservers.com; nsf.roodnservers.com)【973984854393351†L123-L143】.
3. **TTP Mapping:** Mapped observed behaviors to MITRE ATT&CK tactics including reconnaissance (T1589 – DNS/registrar collection), initial access (T1078 – stolen credentials), credential access (T1557.001 – DNS spoofing), execution (T1059 – command-line), collection (T1119 – credential/token collection), and C2 communications (T1071.001 – HTTPS exfiltration)【973984854393351†L94-L123】.
4. **Reporting & Mitigation:** Produced an executive summary and technical report (included in this repo) with recommendations for DNSSEC adoption, MFA enforcement on registrars, DNS and certificate monitoring, and continuous IOC tracking【973984854393351†L150-L166】.

## Key Findings & IOCs
| IOC Type | Value | Context |
|---------|-------|---------|
| IP Address | 185.64.105.100 | Sea Turtle operational node【973984854393351†L123-L133】 |
| IP Address | 178.17.167.51 | Sea Turtle operational node【973984854393351†L123-L133】 |
| IP Address | 48.32.100.62 | Hosted malicious nameserver【973984854393351†L139-L141】 |
| Hostname | ns@rotdnservers.com | Actor-controlled nameserver【973984854393351†L134-L138】 |
| Hostname | nsf.roodnservers.com | Actor-controlled nameserver【973984854393351†L134-L138】 |
| MITRE Group ID | G1041 | Sea Turtle (MITRE ATT&CK)【973984854393351†L142-L148】 |
| Associated Groups | Teal Kurma, Marbled Dust, Cosmic Wolf, SILICON | Related APT groups【973984854393351†L146-L148】 |

## Mitigation & Recommendations
1. **Implement DNSSEC:** Sign DNS records cryptographically to prevent tampering and protect against hijacking【973984854393351†L150-L156】.
2. **Enable MFA & Secure Registrar Accounts:** Use multi-factor authentication on domain registrar and administrator accounts【973984854393351†L158-L159】.
3. **Monitor DNS & Certificate Changes:** Regularly monitor for unexpected DNS changes and certificate issuance via tools like Censys and crt.sh【973984854393351†L160-L162】.
4. **Integrate Threat Feeds:** Use MISP, VirusTotal, and ThreatFox to track IOCs and stay updated on Sea Turtle activity【973984854393351†L163-L165】.

## Conclusion
Sea Turtle is a persistent DNS hijacking threat actor targeting critical infrastructure and telecom networks across the Middle East, North Africa and Europe【973984854393351†L80-L93】. By implementing strong DNS security, credential protections and continuous monitoring, organizations can reduce the risk of stealthy Sea Turtle campaigns【973984854393351†L167-L175】.

## Repository Structure
- `TECHNICAL REPORT ON SEA TURTLE THREAT GROUP.pdf` – Full technical report.
- `screenshot.png` – Assignment task overview.
- `README.md` – This summary.

## Credits & References
This project was completed by Kiridi David Ebi as part of the SOC Team. References include MITRE ATT&CK, Cisco Talos, Ponemon Institute, ThreatFox and VirusTotal【973984854393351†L178-L183】.
