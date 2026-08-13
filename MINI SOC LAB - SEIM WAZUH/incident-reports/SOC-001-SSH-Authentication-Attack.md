# SOC-001 — SSH Authentication Attack

## Summary
A controlled SSH authentication attack was generated from the Kali attacker VM against the monitored Ubuntu endpoint.

## Source / Target
- Attacker: Kali Linux
- Source IP: 192.168.56.101
- Target: SOC-Victim-Ubuntu
- Target IP: 192.168.56.107
- Service: SSH / TCP 22
- Test username: fakeuser

## Evidence
Victim SSH logs recorded repeated failed authentication and invalid-user activity.

## SIEM Detection
Wazuh rule **5710** was observed for invalid SSH-user activity.

## Status
Detected and documented.

## Follow-up
Validate repeated-attempt correlation (for example, rule 5712) in a fresh controlled run before claiming brute-force correlation as confirmed.
