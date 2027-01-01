# SOC Home Lab — Detection Engineering with Wazuh

A hands-on home lab where I build a small SOC environment, run real attacks against it, then detect and analyze them with a SIEM. Each write-up follows one attack from execution to detection to analysis, the way a Tier 1 SOC analyst works a ticket.

## Overview

The goal is to practice the full blue team workflow: attack, detect, triage, lessons learned.

I deploy a Wazuh SIEM, enroll agents on two machines, launch attacks from an attacker VM, then investigate the resulting alerts. For each one I answer the same questions: who, what, when, from where, and whether the attack actually succeeded.

## Architecture

Three virtual machines on VMware Workstation, NAT network 192.168.64.0/24.

- **Wazuh server** (192.168.64.30): the SIEM, running the manager, indexer and dashboard. Amazon Linux 2023, deployed from the official OVA 5.0.0.
- **ubuntu-lab** (192.168.64.10): the target, running a Wazuh agent that forwards its logs.
- **Kali** (192.168.64.20): the attacker, also running an agent so its own activity is visible.

Data flows from the agents to the Wazuh manager, then to the indexer, then to the dashboard. All VMs use fixed IPs, and the Wazuh certificate is bound to the server IP.

## Skills demonstrated

- SIEM deployment and agent enrollment (Wazuh 5.0)
- Certificate and PKI troubleshooting (SAN mismatch, regenerating the manager certificates)
- Running and understanding attacks (brute force, port scanning)
- Alert triage and analysis (MITRE ATT&CK mapping, log field analysis)
- Building custom dashboards and visualizations
- Understanding detection coverage and its gaps (host-based vs network-based detection)

## Write-ups

- [SSH brute force detection](writeups/01-ssh-brute-force-detection.md): detecting an automated SSH password attack and confirming it failed.

More coming as the lab grows: network segmentation, a network IDS layer with Suricata, and custom detection rules.

## Tools

Wazuh, VMware Workstation, Kali Linux, hydra, nmap, Linux (Ubuntu, Amazon Linux).

## About me

Former network technician (apprenticeship at Dalia SAS), moving into cybersecurity and SOC analysis. Currently preparing the CompTIA Security+ (SY0-701). This lab is my practice ground and my proof of work.
