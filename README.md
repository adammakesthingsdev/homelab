# Homelab
This repository serves as an overview of my personal homelab. I do my best to update this sheet whenever a major change is made.

## Physical computers
The (current) sole node runs Proxmox for virtualization and deployment.
- Node A - "Vault"
  - OS: Proxmox
  - CPU: Intel Xeon E5-2603 v4 @ 1.70GHz
  - Memory: 4x4GB DDR4
  - SuperMicro X10SRI-F
  - Case: SuperMicro 2U chassis
  - Storage:
    - 1x 2TB - Boot drive / backups
    - 2x 3TB - Mirrored; media / containers

## Networking
My local network powers both day-to-day usage and the homelab itself. My ecosystem of choice is TP-Link's Omada series, which is simply unmatched in "bang for your buck".

Internet access is provided via a multi-gigabit fiber connection.

### Hardware
- Omada ER707-M2 multi-gigabit router
- Generic 8-port 2.5Gb PoE unmanaged switch for APs
- Omada EAP650 and EAP655-Wall multi-gigabit access points
- Omada OC200 hardware controller

### Remote access
There are several mechanisms for accessing the network from the Internet depending on the use case. Firstly, for public-facing HTTPS applications (like my personal portfolio or Immich) a Cloudflare Tunnel is used to proxy traffic through Cloudflare servers to the local network. For some private usage like game servers, traffic is directly port forwarded through the router, though I try to use this as rarely as possible. Lastly, for general purpose remote management, a Wireguard VPN provides seamless access to the entire remote network as if I were plugged directly into the router.

## Services
The following is a very inconclusive list of services/nodes running on the homelab.

|Service|Type|Notes|
|--|--|--|
|Cloudflared|LXC|Client for Cloudflare Tunnel|
|Immich|LXC|Photo and video storage and management|
|Omada|LXC|Software Omada network controller|
|Technitium|LXC|Local DNS server|
|Part-DB|LXC|Electronics parts storage database|
|Portfolio|LXC|[My personal website and portfolio](https://admk.dev/)|
|Home Assistant OS|VM|Home Assistant smart home operating system|
|Media share|LXC|Samba/NFS fileshare for media|
