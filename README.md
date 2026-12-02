# wazuh-homelab

## SPECS

### i7 - 4th Gen
### 8GB RAM (huge downgrade from my 16GB RAM since a slot just stopped working)
### 256GB SSD

## Topology

### Current: 
- Network: 192.168.67.0/24 (its still part of my home network, every device can see it)
- 192.168.67.42: Proxmox VE for VM managing and health checking
- 192.168.67.9: Wazuh VM, containing all of Wazuh services (server, indexer, dashboard)
- 192.168.67.14: Ubuntu Server VM, is being used right now as a Wazuh Agent for log monitoring and alert viewing, will later be used as a victim machine for my IDS implementation

### Planned:
- Network: 192.168.10.0/29 (Everything separated from my home network by OPNSense)
- 192.168.67.42: Still Proxmox VE for handling VMs more easily and keeping port forwarding to Wazuh Dashboard alone
- 192.168.10.1/192.168.67.20: OPNSense VM with 2 interfaces (one pointing to my internal network and the other one to my home network)
- 192.168.10.2: Wazuh VM (Will use port forwarding on OPNSense to easy access from my machine

- OPN Sense will have Suricata implemented as an IDS, so I can analyze incoming (and possibly) malicious traffic.

- Will do some case scenarious when I'm able to.
