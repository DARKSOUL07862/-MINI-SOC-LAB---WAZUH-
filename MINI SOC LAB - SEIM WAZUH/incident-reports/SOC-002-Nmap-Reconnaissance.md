# SOC-002 — Nmap Reconnaissance

## Summary
Kali Linux performed a controlled Nmap service/version scan against the monitored Ubuntu victim.

## Target
192.168.56.107

## Key Observation
The scan identified TCP/22 as open and reported an Ubuntu/OpenSSH service.

## Analyst Interpretation
This represents the reconnaissance phase of an intrusion workflow and establishes attacker-to-target reachability and service discovery.

## Detection Note
A dedicated Nmap alert was not confirmed in the captured Wazuh event evidence. This is documented as a potential network-visibility/detection gap rather than an unsupported claim.

## Status
Attack simulation and evidence collection completed.
