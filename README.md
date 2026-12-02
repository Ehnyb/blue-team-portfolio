# blue-team-portfolio: Managed Security Engagement for a Georgia Steel Fabricator

Five hands-on projects, all delivered as one **simulated managed-IT engagement**: I act as a small IT/security provider taking over a fictional 85-person steel fabrication company in Macon, Georgia, **Kudzu Ridge Steel Co.** See the [engagement scenario](./docs/engagement-scenario.md).

> **Fictional scenario.** Kudzu Ridge Steel Co. is an invented company. Any resemblance to a real business is coincidental, and none of the findings describe a real organization.

**Eniola Omowumi** · B.S. Cybersecurity · CompTIA Security+
[LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE) · [Portfolio](https://YOUR-SITE)

## Projects

| # | Project | What I did for the client | Tools |
|---|---------|---------------------------|-------|
| 1 | [Active Directory Setup & User Management](./01-active-directory-user-management) | Rebuilt identity in a cloud AD lab, audited stale/shared accounts, automated joiner/leaver | Windows Server, AD DS, PowerShell, Azure |
| 2 | [Azure Risk Assessment & GRC](./02-azure-grc-risk-assessment) | 12-item scored risk register, NIST CSF mapping, 90-day plan, executive summary | Azure, Defender for Cloud, NIST CSF 2.0 |
| 3 | [Linux Log Analysis & SIEM](./03-linux-log-analysis-siem) | Detected burst, low-and-slow and successful SSH compromise on the customer SFTP server | Python, Bash, Splunk/Elastic |
| 4 | [Nmap Scanning & Host Enumeration](./04-nmap-network-scanning) | Mapped IT and plant-floor hosts, found flat-network OT exposure, verified segmentation | Nmap |
| 5 | [Web App Scanning with OWASP ZAP](./05-owasp-zap-appsec) | Assessed the customer quote portal, triaged 12 alerts to OWASP Top 10 with fixes | OWASP ZAP, Docker |

## Why a steel manufacturer?

Manufacturing is one of the most targeted sectors for ransomware, and the pain is operational: when IT and plant-floor systems (OT) share a network, an office phishing email can stop production. Small fabricators often run legacy servers, flat networks and vendor remote access with a tiny IT budget. That mix is what these projects practice.

## Transparency: what is real and what is simulated

- The company, people, IPs, hostnames and findings are **fictional**. IPs use private ranges or RFC 5737 documentation ranges.
- **Generated and executed locally (real output):** the sample SSH log (`gen_sample_log.py`), the log analyzer results, and the dashboard chart in Project 3.
- **Scripted for you to run in your own lab:** PowerShell (Project 1), Nmap commands (Project 4), ZAP commands (Project 5).
- **Illustrative, not captured from live tools:** the Nmap and ZAP result files are written in the tools' formats to show the analysis workflow. Where you have run the real tools in your own lab, replace them with your actual output and screenshots.

## Skills demonstrated

Identity & access management · GRC and risk scoring · detection engineering · network reconnaissance · OT/IT segmentation · application security triage · security reporting for non-technical owners

## Ethics and scope

Only scan systems you own or have written permission to test. Never commit real credentials, tenant IDs or public IPs.
