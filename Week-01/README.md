# Week 1 – SIEM Architecture & Log Onboarding

## Overview
This week focuses on deploying a Wazuh 4.14.9 all-in-one SIEM lab on Ubuntu Server 26.04 LTS, onboarding the Kali Linux endpoint, verifying log collection and field normalization, and implementing a 90-day alert retention policy.

## Tools & Technologies
- Wazuh 4.14.9 (Manager, Indexer, Dashboard, Filebeat)
- Ubuntu Server 26.04 LTS (`wazuhserver` — `192.168.1.32`)
- Kali Linux (`kali_attacker`, agent ID `001` — `192.168.1.187`)
- VirtualBox
- OpenSearch (Index State Management)

## Work Completed
- Deployed the Wazuh Manager, Indexer, and Dashboard stack (`wazuh-install.sh -a -i`) and verified all three core services running.
- Onboarded the `kali_attacker` Linux endpoint (`ID 001`) via the Wazuh DEB agent and verified active reporting and CIS benchmark SCA scan (`85` passed, `97` failed, `46%` score).
- Generated `su` and `sudo` test events on Kali and verified `223` events in Threat Hunting (`rules 5501`, `5502`, `5402`).
- Documented SIEM lab architecture vs. medium-organization design, data source inventory, and raw-to-normalized log field mapping (`MITRE T1548.003`).
- Measured the daily alert index (`wazuh-alerts-4.x-2026.10.22`, `947.7 KB` / `385` alerts, `~2.5 KB` average) and implemented a 90-day OpenSearch ISM retention policy (`soc-lab-retention`).

## Documentation
See [Week1_SIEM_Architecture_Onboarding_Reconciled.pdf](Week1_SIEM_Architecture_Onboarding_Reconciled.pdf) in this folder for architecture diagrams, data source inventory, field mappings, retention policy details, and screenshot evidence.
