# Solver Cybertech: Unified Network and Endpoint Detection Lab

## Overview
Organizations often monitor endpoints without watching network traffic, or watch network flow without host level process context. When an attacker moves laterally, probes internal services, or stages activity after initial access, isolated visibility slows down detection and response.

This **Solver Cybertech** lab demonstrates a unified monitoring pipeline connecting **Suricata `7.0.3`** (network intrusion detection on Ubuntu `ens33`, `192.168.245.181/24`) and **Wazuh SIEM** with **Windows Sysmon** and endpoint telemetry from `DESKTOP-MBALM6D`.

## Key Takeaways
* **Closes visibility gaps between wire and host:** Pairing Suricata network alerts (`eve.json`) with `DESKTOP-MBALM6D` endpoint telemetry gives analysts both traffic context and host level activity in one investigation workspace.
* **Silent misconfigurations kill detection:** A mistyped interface name (`enss3` instead of `ens33`) or a rule placed in the wrong directory (`default-rule-path: /var/lib/suricata/rules`) can leave a sensor running while missing alerts. Verifying config syntax, service logs, and end to end alert delivery prevents false confidence.
* **Structured telemetry speeds up triage:** Forwarding Suricata JSON events into Wazuh lets analysts filter alerts quickly, inspect raw fields (`data.alert.signature`, `data.src_ip`, `data.dest_ip`, `data.dest_port`), and correlate network events with endpoint behavior.
* **Repeatable lab validation:** Testing with a dedicated local rule (`SOLVER CYBERTECH ICMP TEST ALERT`) and active network probing proves the pipeline works from packet capture all the way to dashboard visibility.

## Lab Architecture
* **Network IDS & SIEM (`solver-siem`):** Ubuntu host (`192.168.245.181/24`, interface `ens33`) running Suricata `7.0.3` (`af-packet`) and Wazuh Manager.
* **Endpoint Telemetry (`DESKTOP-MBALM6D`):** Windows host reporting Sysmon and host security events into Wazuh.
* **Log Pipeline:** Suricata outputs JSON events to `/var/log/suricata/eve.json`, ingested by Wazuh via `<localfile>` (`json` format) in `/var/ossec/etc/ossec.conf`.

## Walkthrough & Verification

### 1. Sensor Setup and Interface Alignment
Configured Suricata `7.0.3` on `ens33`, updated rules via `suricata-update`, validated configuration syntax (`suricata -T`), and confirmed healthy service state.

![Suricata Version and Interface](01_suricata_install_and_interface.png)
![Suricata Rules and Config Test](02_suricata_rules_and_config.png)
![Suricata Service Active](03_suricata_service_active.png)

### 2. SIEM Log Ingestion
Configured `/var/ossec/etc/ossec.conf` to ingest `/var/log/suricata/eve.json` as `json` so network alerts flow into Wazuh alongside endpoint events.

![Wazuh ossec.conf Suricata Integration](04_wazuh_ossec_suricata_config.png)

### 3. Detection Testing and Probing
Validated local signature matching (`SOLVER CYBERTECH ICMP TEST ALERT` in `/var/lib/suricata/rules/local.rules`) and performed network probing against `192.168.245.181` to confirm alert generation.

![Suricata Signature Alert in eve.json](05_suricata_signature_test_and_eve_json.png)
![Network Scan Simulation](06_network_scan_simulation.png)

### 4. Triage and Hybrid Visibility
Reviewed Suricata alerts in Wazuh Threat Hunting, inspected event fields, and verified combined network and endpoint visibility across `solver-siem` and `DESKTOP-MBALM6D`.

![Wazuh Dashboard Suricata Alerts](07_wazuh_dashboard_suricata_alerts.png)
![Wazuh Alert Document Details](08_wazuh_suricata_json_details.png)
![Hybrid Network and Endpoint View](09_hybrid_network_and_endpoint_view.png)

## Practical Troubleshooting Lessons
* **Rule directory matters:** Suricata `7.0.3` resolves `rule-files` against `default-rule-path: /var/lib/suricata/rules`. Placing `local.rules` in `/var/lib/suricata/rules/` ensured custom detections loaded properly.
* **Interface verification prevents blind spots:** Checking `journalctl -u suricata` caught the `enss3` typo (`ioctl` MTU lookup failure) before moving on to alert testing.

---
*Built as part of **Solver Cybertech** hands on security engineering and detection architecture work.*
