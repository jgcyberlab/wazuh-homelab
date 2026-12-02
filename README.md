# wazuh-homelab

A home SOC lab built on Proxmox VE to practice blue team skills: log monitoring, alert triage, network intrusion detection, and attack simulation, using Wazuh as the SIEM.

## Goals

- Collect and analyze endpoint logs and alerts with Wazuh
- Detect malicious network traffic with Suricata (IDS) and correlate it in Wazuh
- Isolate the lab from my home network behind a firewall (OPNsense)
- Simulate attacks and document each scenario as a write-up

## Hardware

| Component | Spec |
|---|---|
| CPU | Intel Core i7 (4th gen) |
| RAM | 8 GB (down from 16 GB after a motherboard slot failed) |
| Storage | 256 GB SSD |
| Hypervisor | Proxmox VE |

## Topology

### Current

All lab machines currently sit on my home network (`192.168.67.0/24`) and are reachable by every device on it.

| Host | IP | Role |
|---|---|---|
| Proxmox VE | 192.168.67.42 | Hypervisor, VM management and health monitoring |
| Wazuh | 192.168.67.9 | All-in-one Wazuh (server, indexer, dashboard) |
| Ubuntu Server | 192.168.67.14 | Wazuh agent (log monitoring); future IDS victim |

### Planned

The lab will move to an isolated network (`192.168.10.0/24`) behind an OPNsense VM with two interfaces: WAN on the home network and LAN on the lab network.

| Host | IP | Role |
|---|---|---|
| Proxmox VE | 192.168.67.42 | Stays on the home network for management |
| OPNsense | WAN 192.168.67.20 / LAN 192.168.10.1 | Firewall, router, Suricata IDS |
| Wazuh | 192.168.10.2 | SIEM; dashboard reachable through port forwarding on OPNsense |
| Ubuntu Server | 192.168.10.3 | Wazuh agent and victim machine |
| Attacker (Parrot OS laptop) | home network | Generates attack traffic toward the lab |

```mermaid
flowchart LR
    A[Attacker<br/>Parrot OS laptop] -->|home network<br/>192.168.67.0/24| B[OPNsense + Suricata<br/>WAN .67.20 / LAN .10.1]
    P[Proxmox VE<br/>192.168.67.42] -.manages.-> B
    B --> W[Wazuh<br/>192.168.10.2]
    B --> U[Ubuntu Server<br/>192.168.10.3]
    U -->|agent logs| W
    B -->|Suricata alerts| W
```

## Resource allocation

| VM | RAM |
|---|---|
| Proxmox host | ~1.5 GB |
| Wazuh (indexer heap set to 1 GB) | 3.5 GB |
| OPNsense + Suricata | ~1.5 GB |
| Ubuntu Server | ~1 GB |

**Known limitation:** with only 8 GB, running OPNsense may not be possible. Fallback plan: run Suricata directly on the Ubuntu Server and forward its `eve.json` alerts to Wazuh through the agent.

## Roadmap

- [Done] Install Proxmox VE
- [Done] Deploy Wazuh all-in-one
- [Done] Enroll Ubuntu Server as a Wazuh agent
- [WIP] Deploy OPNsense and move the lab to an isolated network
- [WIP] Set up Suricata as an IDS and integrate it with Wazuh
- [WIP] Run attack scenarios and publish write-ups
- [WIP] Upgrade hardware (more RAM or a dedicated mini PC)

## Attack scenarios

Coming soon. Each scenario will document the attack, the detections triggered in Wazuh/Suricata, and the analysis.

## Lessons learned

- **Intermittent host failures:** the server kept losing access to Proxmox and the VMs, and went into a beep/shutdown loop. After ruling out the power supply and cables, I tested the memory sticks in each slot and found a faulty motherboard RAM slot. The lab now runs on 8 GB, which forced me to tune resource usage, such as capping the Wazuh indexer's JVM heap.
