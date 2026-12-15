# Wazuh SIEM Deployment and macOS Endpoint Integration

**Date:** December 15, 2026  
**Status:** Deployment and endpoint connectivity verified

## Objective
Build an all-in-one Wazuh security monitoring environment on an Apple Silicon Mac and verify that a macOS endpoint can register and communicate with the manager.

## Environment

| Component | Configuration |
|---|---|
| Host | Apple M2 MacBook, 16 GB RAM |
| Virtualization | UTM / QEMU, ARM64 |
| Guest | Ubuntu Server 24.04.5 LTS |
| VM resources | 4 vCPUs, 8 GiB allocated RAM, 80 GiB virtual disk |
| Storage | LVM, 76 GiB root logical volume, ext4 |
| Network | UTM shared network, DHCP |
| SIEM | Wazuh 4.14.11, all-in-one |
| Endpoint | macOS 26.2, ARM64, agent v4.14.11 |

## Architecture

```mermaid
flowchart TD
    A[macOS Wazuh agent] -->|TCP 1514 telemetry / 1515 enrollment| B[Wazuh manager on Ubuntu VM]
    B --> C[Filebeat]
    C --> D[Wazuh indexer]
    D --> E[Wazuh dashboard]
    F[Mac web browser] -->|HTTPS 443| E
    G[Mac Terminal] -->|SSH 22| B
```

## Deployment methodology
1. Created an ARM64 Linux VM in UTM and selected Ubuntu Server rather than Desktop to reduce resource overhead.
2. Configured DHCP networking and expanded the root logical volume from approximately 38.47 GiB to 76 GiB before installation.
3. Installed Ubuntu and OpenSSH, connected from macOS using SSH, and applied OS updates.
4. Downloaded the official Wazuh 4.14 installation assistant and ran the all-in-one installation within Ubuntu.
5. Verified all four central services with `sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat`.
6. Opened the dashboard over HTTPS on the private VM network.
7. Installed the matching macOS ARM64 agent using the dashboard-generated commands on the local macOS shell, then started its launch daemon.
8. Confirmed agent 001 (`macbook-m2`) changed from Pending to Active and reported macOS 26.2 and version 4.14.11.

## Troubleshooting and lessons learned
- The Linux central-component installer failed on macOS because APT/YUM were unavailable. The correct installation environment was the Ubuntu VM.
- The macOS agent package installation initially failed in the remote Linux SSH shell because the macOS `installer` utility was unavailable. Exiting SSH and installing locally resolved the issue.
- A subsequent installer invocation reported already-installed components. No overwrite or destructive reinstall was needed.
- Administrator password rotation was demonstrated using the Wazuh password tool. Credentials are intentionally excluded; a final private rotation is not independently verified.
- No shared host directory was configured. The shared network is not equivalent to complete network isolation.

## Validation
All four central services returned `active`; the dashboard loaded; one macOS agent was shown as Active. A separate controlled SSH authentication exercise confirmed manager-side log collection, rule matching and dashboard indexing. Endpoint-specific alert generation is a future validation exercise.

## Security and operational considerations
- Keep management interfaces on the private lab network; do not expose them to the public internet.
- Rotate any credentials previously visible in screenshots; store credentials privately.
- Configure SSH key authentication and a stable manager address as follow-up hardening tasks.
- Monitor disk and memory usage; the single-node environment is intended for learning, not production availability.

## References
- https://documentation.wazuh.com/current/quickstart.html
- https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-macos.html

## Evidence handling
This report is based on observed terminal and dashboard output. No credentials, original screenshots or full network captures are included. Review any additional evidence before public upload.
