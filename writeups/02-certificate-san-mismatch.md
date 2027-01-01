# Fixing a Wazuh enrollment failure caused by a certificate SAN mismatch (error 9025)

## Objective
Diagnose and fix a TLS certificate problem that stopped agents from enrolling with the Wazuh manager after the manager's IP address changed. This write-up focuses on the root cause analysis and the reasoning behind each step, not just the commands.

## Environment
- Wazuh 5.0 manager (OVA, Amazon Linux 2023)
- Lab network, manager moved to a fixed address 192.168.64.30 (it had first booted on 192.168.64.131)
- Agents running on Ubuntu Server and Kali Linux

## Why I changed the manager IP
The manager had first booted on a DHCP-assigned address (192.168.64.131). A DHCP address can change over time, and if the manager's address changes, the agents no longer reach it and enrollment and log forwarding break. To make the setup reliable and easier to access, I gave the manager a fixed address (192.168.64.30).

That deliberate change is what surfaced the certificate problem below : the certificates had been issued for the old address and did not follow the move.

## The problem
After moving the manager to the fixed IP, creating an enrollment token failed with :

ERROR 9025 : Enrollment token refused: address not in certificate SAN

Agents could not register with the manager.

<img width="967" height="30" alt="image" src="https://github.com/user-attachments/assets/654b0cf7-d1c8-452e-b2c7-c1e2e44a3ed6" />


## Root cause
Wazuh agents and the manager communicate over TLS. The manager presents a certificate to prove its identity, and the certificate contains a field called the SAN (Subject Alternative Name) that lists the addresses the certificate is valid for.

The certificates had been generated at first boot, when the manager was on 192.168.64.131, so that old address was baked into the SAN. Once the manager moved to 192.168.64.30, the address the agents were contacting was no longer listed in the SAN, so the certificate check failed and enrollment was refused.

A certificate is signed by a CA, and the signature covers the whole content, including the SAN. That means a certificate cannot be edited in place: changing the SAN would break the signature and invalidate it. The only way to change the SAN is to regenerate the certificate with the new address and have the CA sign it again.

## The fix
1. Stopped the manager service (systemctl stop wazuh-manager) so the certificates could be swapped safely.
2. Set the new address in the SAN configuration file (local.env), for both the REMOTED service (which talks to agents) and the APID service (the management API), pointing them at 192.168.64.30.
3. Locked down the config file (chown root:root, chmod 600) so only root can read it, since it holds sensitive configuration.
4. Backed up the old certificates by moving them (not deleting) into a backup folder, so a rollback was possible if the regeneration failed.
5. Regenerated the certificates. The resolve-credentials --install command reads the SAN from local.env and issues new certificates with the correct address, then installs them into the active certs folder. A stamp step publishes them as the current set.
6. Started the manager service again (systemctl start wazuh-manager), now running with the new certificates.
7. Tested the fix by recreating the enrollment token pointed at 192.168.64.30, the exact action that had failed before.

<img width="501" height="46" alt="image" src="https://github.com/user-attachments/assets/7721c520-5f4b-4e80-96ab-a82d329e6d4b" />


## Verification
The enrollment token was created successfully, with no 9025 error. That confirmed the new certificate's SAN now matched the manager's address, and agents were able to enroll again.

<img width="1565" height="205" alt="image" src="https://github.com/user-attachments/assets/82a9b950-7b2f-4061-83d0-e3cc0eff81ce" />


## What I learned
- A TLS certificate proves a host's identity and is only valid for the addresses listed in its SAN.
- There are two separate layers: reaching a host (the correct IP, so the agent knows where to connect) and trusting it (the certificate, so the agent knows it is the real manager). The IP was fine here, the trust layer was broken.
- A signed certificate cannot be edited. Any change to its content, including the SAN, requires regenerating and re-signing it.
- A configuration file only sets the instruction. The certificate has to be regenerated for the new SAN to actually take effect. Editing local.env alone does nothing to the existing certificates.
- Moving the old certificates instead of deleting them kept a safe rollback path.
