# SOC-001 — SSH Authentication Investigation

**Date:** December 15, 2026  
**Disposition:** Benign true positive — authorized lab simulation  
**Severity:** Low (Wazuh rule level 5)

## Objective
Investigate a controlled failed SSH authentication attempt, correlate SIEM detections with original system logs, determine scope and document a defensible classification.

## Environment and detection
The Wazuh manager monitored its Ubuntu Server SSH service through journald. An authorized test from the macOS host targeted a nonexistent account named `labtest`.

| Field | Observed value |
|---|---|
| Wazuh rule | 5710 |
| Description | sshd: Attempt to login using a non-existent user |
| Affected agent | 000 (manager itself) |
| Source | Lab macOS host (private IP omitted) |
| Destination | Ubuntu lab server (private IP omitted) |
| Source port | 60289 |
| Destination port | 22 (configured SSH service; not a decoded event field) |
| Username | labtest |
| Process | sshd, PID 66570 |
| Decoder | sshd |
| Log source | journald |
| Detection count | 2 matching alerts |

## Investigation methodology
1. Searched Threat Hunting events using `rule.id:5710 OR rule.id:5716`.
2. Expanded the latest event and inspected the original log, rule metadata and decoded fields.
3. Pivoted on the source IP and SSH rule group over the displayed 24-hour window. This returned two rule 5710 alerts, with no additional matching alerts or successful authentication alerts in those results.
4. Independently reviewed SSH service logs in the 10-minute window around the event:

```bash
sudo journalctl -u ssh --since "2026-12-15 10:45:00 UTC" --until "2026-12-15 10:55:00 UTC" --no-pager
```

## Correlated timeline

| Time (UTC) | Observed activity |
|---|---|
| 10:47:31 | Invalid user labtest; source port 60289 |
| 10:47:41 | PAM reports unknown user |
| 10:47:41 | PAM authentication failure |
| 10:47:43 | Failed password for invalid user labtest; source port 60289 |
| 10:47:45 | Connection closed during preauthentication |

All five reviewed log lines share SSH process ID 66570. The entries containing a source port identify the same port, 60289. The Wazuh dashboard shows two detections at approximately 02:47:32 and 02:47:44 PST, corresponding to the UTC event sequence. These observations support correlation to one SSH connection, not two independent attacks.

## Evidence excerpt (source IP and hostname redacted)

```text
Dec 15 10:47:31 [LAB_SERVER] sshd[66570]: Invalid user labtest from [LAB_HOST_IP] port 60289
Dec 15 10:47:43 [LAB_SERVER] sshd[66570]: Failed password for invalid user labtest from [LAB_HOST_IP] port 60289 ssh2
Dec 15 10:47:45 [LAB_SERVER] sshd[66570]: Connection closed by invalid user labtest [LAB_HOST_IP] port 60289 [preauth]
```

## MITRE ATT&CK mappings
- [T1110.001 — Password Guessing](https://attack.mitre.org/techniques/T1110/001/), Credential Access.
- [T1021.004 — SSH](https://attack.mitre.org/techniques/T1021/004/), Lateral Movement.

These are the detection rule's mappings, not proof of a successful credential attack or lateral movement.

## Final assessment
The rule correctly detected invalid-user authentication activity. The source and targeted username correspond to the authorized lab exercise. The reviewed journal entries show authentication failure followed by connection closure before authentication completed. No successful authentication or session establishment is evidenced for this connection.

Classify as **benign true positive** and close the simulated case with no containment action required. The number of alerts alone does not establish brute force. For an unknown real-world source, verify authorization, examine successful logins and surrounding activity, and escalate if evidence supports malicious intent.

## Limitations and follow-up
The scope is limited to the reviewed indexed alerts and SSH service journal for the specified window. Absence of matching alerts does not establish absence of all activity. No packet capture was reviewed for this incident. No macOS-specific security alert was validated by this exercise.

## Skills demonstrated
SIEM querying, alert triage, log normalization, Linux authentication analysis, indicator pivoting, timestamp normalization, event correlation, MITRE ATT&CK interpretation and incident reporting.
