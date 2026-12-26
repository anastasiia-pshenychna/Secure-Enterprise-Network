# Secure Enterprise Network Design | Cisco Packet Tracer
The project focuses on network segmentation, secure inter-site communication, access control and high availability. I implemented VLANs, site-to-site IPsec VPNs, ACLs, NAT/PAT and a dedicated DMZ.

To evaluate network resilience, I simulated a primary WAN link failure and verified that connectivity was restored automatically through an encrypted backup VPN tunnel.

![Packet Tracer topology showing the ISP, three sites, the dedicated A–B link and the DMZ](topology.png)

## What happened when the link failed?

I disabled Serial0/3/0 on R-A and checked the route to branch B (172.20.64.0/18). A floating static route took over. I then sent traffic between the sites and checked the IPsec counters. After I restored the link, the router preferred the original path again.

| State | Next hop on R-A | Administrative distance |
| --- | --- | ---: |
| Dedicated link available | 10.255.0.2 | 1 |
| Dedicated link down | 199.46.45.1 via ISP | 200 |
| Dedicated link restored | 10.255.0.2 | 1 |

During the outage, [PC-B1 sent four pings](evidence/ping.png) to 10.65.30.10. The first two timed out and the last two succeeded. On R-A, the [IPsec counters for peer 199.46.45.10](evidence/ipsec.png) rose from zero to **2 encrypted and 2 decrypted packets**. The test showed that connectivity recovered over the VPN after an interruption.

After I re-enabled the serial interface, [R-A selected the dedicated path again](evidence/restored.png).

## Network design

| Site | Address block | Role |
| --- | --- | --- |
| A | 10.65.0.0/16 | Head office, DHCP, DNS, internal services, marketing Wi-Fi and a DMZ |
| B | 172.20.64.0/18 | Branch with a dedicated link to A and an IPsec backup |
| C | 192.168.224.0/22 | Branch connected to A over site-to-site IPsec |

I used VLANs to separate user groups, ACLs to restrict access to branch servers and PAT for outbound connectivity. The DMZ contains web, mail and FTP servers.

## Other checks from the lab

- **Branch access.** PC-C1 opened the internal page at 192.168.224.10. PC-C2 could not open it. During the test, [ACL 140 on R-C](evidence/acl.png) recorded 27 matches on the rule denying access to this server.
- **Address translation.** [R-A recorded four ICMP translations](evidence/pat.png) from PC-A1 (10.65.10.100) to 199.46.45.2 for traffic to 199.46.45.3.
- **DHCP and DNS.** PC-A1 received 10.65.10.100/24 with gateway 10.65.10.1 and used 10.65.30.10 for DHCP and DNS. The browser opened `www.enterprise.test`.
- **External access.** PC-External reached the public web page at 199.46.45.4. The internal server at 10.65.30.10 did not respond to external pings. External FTP and mail access remain unverified.

This repository documents a simulated network. The serial link approximates a T1 circuit. The VPN settings reflect Packet Tracer lab constraints and are unsuitable for production deployment.
