# Detecting an SSH Brute Force Attack with Wazuh

## Objective

Simulate an automated SSH password-guessing attack against a Linux host, detect it with Wazuh, and triage it the way a SOC analyst would: identify the source, the target, the targeted account, and whether the attack succeeded.

## Environment

- **Attacker**: Kali (192.168.64.20)
- **Target**: ubuntu-lab (192.168.64.10), with a Wazuh agent installed
- **SIEM**: Wazuh server (192.168.64.30)

The target runs a Wazuh agent that forwards its authentication logs to the manager.

## The attack

**Step 1: create a small password list.**

On Kali, I created a short file of deliberately wrong passwords. For a detection test there is no need for a real wordlist, the point is to generate failed attempts, not to break in.

```bash
nano pass.txt

```
<img width="200" height="286" alt="image" src="https://github.com/user-attachments/assets/2f1649da-0bd3-4956-bbed-ab488fe8cf35" />

**Step 2: launch the brute force with hydra.**

```bash
hydra -l zizou -P pass.txt ssh://192.168.64.10
```
<img width="1050" height="228" alt="image" src="https://github.com/user-attachments/assets/835b58e6-cef7-4277-8f2a-b59f31629788" />


Flag logic:
- `-l` is a single login, `-L` is a list of logins
- `-p` is a single password, `-P` is a password list
- `ssh://IP` is the target service and host

Result: `0 valid password found`. Every attempt failed, which is exactly what I wanted: no real compromise, just noise to detect.

## Detection in Wazuh

Wazuh correlated the repeated failures into a single Brute Force finding, mapped to MITRE ATT&CK technique T1110 (Brute Force), tactic TA0006 (Credential Access).

<img width="1904" height="895" alt="image" src="https://github.com/user-attachments/assets/31e1fff8-a6fd-4c8c-9439-ca00407ead00" />


The key fields from the alert:
- `event.action`: authentication-failure (a failed login)
- `event.outcome`: failure (the attempt did not succeed)
- `source.ip`: 192.168.64.20 (the attacker, Kali)
- `host.hostname`: ubuntu-lab (the victim)
- `related.user`: zizou (the targeted account)
- `@timestamp`: all clustered within seconds, which points to an automated tool

<img width="1152" height="927" alt="Sans titre" src="https://github.com/user-attachments/assets/8eec4245-1ba8-40d5-94b5-0221918fedd4" />


Raw log sample: `PAM ... authentication failures; ... rhost=192.168.64.20 user=zizou`

## Triage and analysis

I worked the alert like a real ticket and answered it from the dashboard.

1. How many attempts? Around 190 failures spiking in a few seconds, so automated, not human error.
2. Source? A single IP (192.168.64.20) hammering one host.
3. Targeted account(s)? Only `zizou`, confirmed with a terms aggregation on `related.user`.
4. Did any attempt succeed? No. Important nuance: a successful login would not be tagged as Brute Force, so to be sure I checked every authentication event from the source, not just the brute force view. All of them were failures.
5. Verdict: true positive (real attack pattern), but benign here since the source is my own attacker VM.

In a real environment the next steps would be containment (block the source IP, disable or reset the account if it was compromised), then hardening (SSH key authentication instead of passwords, fail2ban, MFA).

## Key finding: the host-based blind spot

I also ran a stealth port scan from Kali:

```bash
sudo nmap -sS -p- 192.168.64.10
```

Wazuh detected nothing. A SYN scan never completes the TCP handshake, so it leaves no trace in the host's authentication logs, and Wazuh (a host-based IDS) only sees what reaches those logs.

The lesson: a host-based IDS catches noisy, log-generating activity (failed logins, file changes, privilege escalation) but is blind to stealthy network scans. Covering those needs a network IDS such as Suricata that inspects traffic on the wire. This is the difference between host-based and network-based detection, seen in practice.

## Lessons learned

- Brute force is loud and reliably detected. Stealth scans are quiet and need network-level detection.
- A raw alert count is misleading until you break it down by source and by account with aggregations.
- To answer "did they get in?", never rely on the brute force view alone. Check every authentication event from the source, including successes.
- Defense in depth: host logs (Wazuh) plus network detection (Suricata, planned) cover each other's gaps.
