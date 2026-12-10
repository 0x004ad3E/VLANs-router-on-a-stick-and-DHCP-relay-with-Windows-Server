# VLANs, router-on-a-stick and DHCP relay with Windows Server

## The big picture

One Windows Server hands out IP addresses to three separate networks (VLANs), even though it is plugged into only one of them.

<img width="1344" height="784" alt="grafik" src="https://github.com/user-attachments/assets/9fa37001-4df3-487d-9362-1eff67116e7c" />


Each VLAN is its own IP subnet. The router has a gateway address in every VLAN, and one trunk cable links it to the switch.

## Who knows what

Each device knows only one part of the picture. DHCP works across VLANs because each one passes its part to the next.

| Device | Works with | Its job in DHCP |
| --- | --- | --- |
| Managed switch | VLAN IDs (Layer 2) | Puts each port in a VLAN and tags frames on the trunk to the router |
| Router | VLAN IDs and IP subnets (Layer 2 + 3) | Has one gateway IP per VLAN and knows which subnet a request came from |
| DHCP relay (on the router) | IP addresses | Forwards the client's broadcast to the DHCP server as unicast and writes GIADDR |
| Windows DHCP | IP subnets and scopes (Layer 3) | Matches GIADDR to a scope and offers an address from it |

Remember it as: **switch = VLANs, router = VLANs + subnets, Windows DHCP = subnets + scopes.** Windows Server never needs to know a VLAN number.

## Router-on-a-stick: how the router knows the networks

The router knows the three networks because you configure them. On its single LAN port you create one virtual sub-interface per VLAN, each with a gateway IP. This setup is called **router-on-a-stick**.

<img width="1344" height="608" alt="grafik" src="https://github.com/user-attachments/assets/1d49763b-7f44-411b-9fb9-4bbbf2e97c8b" />


The switch tags every frame on the trunk with its VLAN ID. The router reads the tag and passes the frame to the matching sub-interface. Once the interfaces are up, the three subnets show up in the routing table as directly connected, so you add no static routes.

## Windows Server DHCP scopes

Windows Server does not discover the three networks on its own. You create one scope per subnet by hand, each with its own gateway option.

| Scope | Network | Address pool | Default gateway (option 003) | DNS server (option 006) |
| --- | --- | --- | --- | --- |
| Scope 1 | 192.168.10.0/24 | 192.168.10.100 – .200 | 192.168.10.1 | 192.168.30.10 |
| Scope 2 | 192.168.20.0/24 | 192.168.20.100 – .200 | 192.168.20.1 | 192.168.30.10 |
| Scope 3 | 192.168.30.0/24 | 192.168.30.100 – .200 | 192.168.30.1 | 192.168.30.10 |

- The gateway option differs per scope: each client must use the router address **in its own VLAN**.
- DNS is the same everywhere: the Windows Server itself.
- The server has a static address, 192.168.30.10/24 with gateway 192.168.30.1. Keep it outside the pool. Scope 3 is only needed if other devices in VLAN 30 want DHCP.
- The gateway setting on the server matters: replies to clients in VLAN 10 and 20 leave the server through 192.168.30.1.

## DHCP relay step by step

A new client has no IP address, so it shouts a broadcast. Broadcasts never cross a router. **DHCP relay** (Cisco calls it *IP helper*) lets the router pick up that broadcast and send it straight to the DHCP server.

<img width="1344" height="806" alt="grafik" src="https://github.com/user-attachments/assets/17112d69-c6c7-40ab-b929-6793861d1fa6" />


The router uses two separate things to deliver step 3:

- **Where to send it:** the relay destination you configured, 192.168.30.10.
- **Which way out:** its routing table. 192.168.30.10 sits in 192.168.30.0/24, so the packet leaves through the VLAN 30 sub-interface.

The reply comes back to the GIADDR address (192.168.10.1). The router then passes it on to the client in VLAN 10.

## GIADDR: how Windows DHCP picks the scope

**GIADDR** (Gateway IP Address) is a field inside every DHCP message. When the router relays a request, it writes into GIADDR the IP of the interface that heard the client. That is the only clue the server gets about where the client lives.

<img width="1344" height="564" alt="grafik" src="https://github.com/user-attachments/assets/f24b54a9-a817-4c4c-ad83-db67a5810458" />


| GIADDR received | Scope chosen | Client gets |
| --- | --- | --- |
| 192.168.10.1 | Scope 1 (192.168.10.0/24) | 192.168.10.x, gateway .10.1 |
| 192.168.20.1 | Scope 2 (192.168.20.0/24) | 192.168.20.x, gateway .20.1 |
| 192.168.30.1 | Scope 3 (192.168.30.0/24) | 192.168.30.x, gateway .30.1 |

Windows Server never sees a VLAN tag. It knows only subnets, and GIADDR tells it which subnet to use.

## Configuration checklist

Three devices need configuring. If any one is missing, clients outside VLAN 30 get no address.

**Managed switch**

- [ ] Create VLANs 10, 20 and 30
- [ ] Assign access ports: each client port in its VLAN, the server port in VLAN 30
- [ ] Make the port to the router a trunk carrying VLANs 10, 20 and 30 (tagged)

**Router**

- [ ] Create three sub-interfaces on the LAN port, one per VLAN tag
- [ ] Give them 192.168.10.1/24, 192.168.20.1/24 and 192.168.30.1/24
- [ ] Turn on DHCP relay (IP helper) on the VLAN 10 and VLAN 20 interfaces, pointing to 192.168.30.10

**Windows Server**

- [ ] Static IP 192.168.30.10/24, gateway 192.168.30.1
- [ ] Install the DHCP Server role (and authorize it, if the server is in an Active Directory domain)
- [ ] Create scopes 1–3 with their pools
- [ ] Set options per scope: gateway (003) and DNS (006)
- [ ] Activate the scopes

Relay on the VLAN 30 interface is optional. The server sits in VLAN 30, so it hears those broadcasts directly. It then picks Scope 3 from the subnet of its own network card, since there is no GIADDR.

## Key points and self-check

1. The router knows the three networks because you give it one sub-interface with an IP address per VLAN. Those networks then show up as directly connected routes.
2. Windows Server knows the networks only because you create the scopes by hand.
3. Broadcasts stop at the router. DHCP relay turns the client's broadcast into a unicast packet sent to 192.168.30.10.
4. Two mechanisms work together: relay gives the **destination** (192.168.30.10), and the routing table gives the **way out** (the VLAN 30 interface).
5. GIADDR is the IP of the router interface that heard the request. Windows DHCP picks the scope whose subnet contains it.
6. The same design scales: 100 VLANs can share one central DHCP server.

**Test yourself**

- You add a second DHCP server at 192.168.30.20. What do you change?

  The DHCP relay destination on the router. The VLAN IPs and the switch stay the same, and the routing table already reaches 192.168.30.0/24.
- A request arrives with GIADDR 192.168.20.1. Which scope answers?

  Scope 2 (192.168.20.0/24). The client gets gateway 192.168.20.1.
- Does Windows Server need a network card in each VLAN?

  No. One card in VLAN 30 is enough, as long as relay is set up and the server's gateway is 192.168.30.1.
- Clients in VLAN 10 get no address, but VLAN 30 clients do. What do you check first?

  The relay (IP helper) on the router's VLAN 10 interface, and that VLAN 10 is allowed on the trunk.
