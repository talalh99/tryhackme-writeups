# Extending Your Network

**Path:** Pre Security (SEC0)
**Status:** Completed
**Date completed:** Dec 12, 2026

## 1. Objective
Learn about the technologies used to extend networks out onto the Internet — port forwarding, firewalls, VPNs, and LAN networking devices — and why they're needed.

## 2. Tools used
- TryHackMe in-browser lab environment
- Firewall rules simulator
- Network simulator (routing simulation)

## 3. Commands / steps taken
- Task 1: Introduction to Port Forwarding. Task 2: Firewalls 101.
- Task 3 practical — firewall simulation: the website at 203.0.110.1 was under attack, malicious packets in red, legitimate in green, protocol to block was port 80. I messed up first and the server went down. Then I figured out I needed to be on port 80 to block the red bad packets: added rule Source 198.51.100.34 → Destination 203.0.110.1, Port 80, DROP. Saved the server, flag: `THM{FIREWALLS_RULE}`.
- Task 4: VPN Basics. Task 5: LAN Networking Devices.
- Task 6 practical — network simulator: sent a TCP packet from computer1 to computer3 (data "hi") across switch1 → router → switch2. The network log broke down every step: ARP request/response to find the router, routing (computer3 is not on my local network, sending to gateway: router), ARP for computer3, then the TCP handshake — SYN, SYN/ACK, ACK, handshake complete — then the TCP packet and its ACK back. Flag: `THM{YOU'VE_GOT_DATA}`.

## 4. Key takeaway
Extending a network means controlling what gets in and out. Firewalls enforce rules by source, destination, and port — blocking the attacker's IP on port 80 stopped the malicious traffic while legitimate traffic still got through. The simulator showed how a packet actually travels: ARP to find devices, routing through the gateway when the destination isn't local, and the TCP handshake before any data moves.

## Screenshots
![Firewall start](images/fw-01-start.png)
![Server down](images/fw-02-server-down.png)
![Firewall rule](images/fw-03-rule.png)
![Firewall flag](images/fw-04-flag.png)
![Network simulator](images/net-01-sim.png)
![Send TCP packet](images/net-03-send.png)
![Network log](images/net-04-log.png)
![Network log ARP](images/net-05-log2.png)
![Data flag](images/net-02-flag.png)
