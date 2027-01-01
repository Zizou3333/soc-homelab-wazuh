# soc-homelab-wazuh
Home SOC lab : attack, detect and analyze with Wazuh


SOC Home Lab — Detection Engineering with Wazuh

A hands-on home lab where I build a small SOC environment, run real attacks against it, and detect and analyze them with a SIEM. Each write-up follows one attack from execution to detection to analysis, the way a Tier 1 SOC analyst would work a ticket.

Built and documented by Zinédine Osmane while preparing for the CompTIA Security+ (SY0-701) and targeting a SOC analyst role.

Overview

The goal of this lab is to practice the blue team workflow end to end: attack → detect → triage → lessons learned.

I deploy a Wazuh SIEM, enroll agents on two machines, launch attacks from an attacker VM, and then investigate the resulting alerts: who, what, when, from where, and whether the attack succeeded.

Architecture
Machine	IP	Role
Wazuh server (OVA 5.0.0, Amazon Linux 2023)	192.168.64.30	SIEM: manager + indexer + dashboard
ubuntu-lab	192.168.64.10	Target + Wazuh agent
Kali	192.168.64.20	Attacker + Wazuh agent
Virtualization: VMware Workstation, NAT network 192.168.64.0/24
Data flow: agents → Wazuh manager → indexer → dashboard
All VMs use fixed IPs; the Wazuh certificate's SAN is bound to the server IP.
Skills demonstrated
SIEM deployment and agent enrollment (Wazuh 5.0)
Certificate / PKI troubleshooting (SAN mismatch, regenerating manager certs)
Running and understanding attacks (brute force, port scanning)
Alert triage and analysis (MITRE ATT&CK mapping, log field analysis)
Building custom dashboards and visualizations (terms aggregations)
Understanding detection coverage and gaps (HIDS vs NIDS)
Write-ups
SSH brute force detection — detecting an automated SSH password attack and confirming it failed.

(More coming as the lab grows: network segmentation, a NIDS layer with Suricata, custom detection rules.)

Tools

Wazuh · VMware Workstation · Kali Linux · hydra · nmap · Linux (Ubuntu, Amazon Linux)

About me

Former network technician (apprenticeship at Dalia SAS), transitioning into cybersecurity / SOC analysis. Preparing the CompTIA Security+ (SY0-701). This lab is my practice ground and my proof of work.
