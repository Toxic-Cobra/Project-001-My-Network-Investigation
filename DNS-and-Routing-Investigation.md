\# Project 001 — Network Investigation



\## Task 003 — DNS and Routing Investigation



\### 1. Objective



The objective of this investigation was to examine how a Windows computer handles DNS configuration, DNS caching, domain resolution, and network routing.



The investigation focused on identifying the configured DNS server, examining cached DNS records, analyzing DNS responses, and understanding how Windows selects routes for local and external network traffic.



\### 2. Tools and Commands Used



\- PowerShell

\- `ipconfig /all`

\- `ipconfig /displaydns`

\- `nslookup`

\- `route print`

\- `Get-DnsClientServerAddress`



\### 3. DNS Configuration Investigation



\*\*Command executed:\*\*

```powershell

ipconfig /all

```



The active Wi-Fi adapter was identified as a Realtek RTL8821CE 802.11ac PCIe Adapter.



\*\*Findings:\*\*

\- DHCP was enabled.

\- The computer was configured to use its local router as its DNS server.

\- The router's private IP address has been omitted from this public report.



\*\*Analysis:\*\*



DHCP (Dynamic Host Configuration Protocol) automatically provides network configuration to a device.



DNS (Domain Name System) translates domain names into IP addresses.



In this configuration, the computer sends DNS queries to its router. The router may forward those requests to an upstream DNS resolver.



\### 4. DNS Cache Investigation



\*\*Command executed:\*\*

```powershell

ipconfig /displaydns

```



A cached record for `images.openai.com` was observed.



\*\*Findings:\*\*

\- The cached IPv4 address was `172.64.152.56`.

\- The record was present in the local DNS cache.



\*\*Analysis:\*\*



The DNS cache temporarily stores previously resolved domain records.



This can reduce lookup time and prevent unnecessary repeated DNS queries.



A cached DNS entry does not independently prove that a user visited a website or established a connection. Background applications and services can also generate DNS requests.



\### 5. DNS Resolution Investigation



\*\*Command executed:\*\*

```powershell

nslookup images.openai.com

```



\*\*Findings:\*\*



The lookup returned four addresses:



IPv4:

\- `172.64.152.56`

\- `104.18.35.200`



IPv6:

\- `2a06:98c1:3103::6812:23c8`

\- `2a06:98c1:310c::ac40:9838`



The response was labeled non-authoritative.



One IPv4 address matched the address observed in the earlier DNS cache investigation.



\*\*Analysis:\*\*



A domain can resolve to multiple IP addresses.



Possible reasons include load balancing, redundancy, and content delivery networks.



IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.



A non-authoritative response is normal when a recursive DNS resolver provides an answer without being authoritative for the domain's DNS zone.



The matching address between the cache and fresh lookup provided a useful cross-check of the observed DNS information.



\### 6. Routing Table Investigation



\*\*Command executed:\*\*

```powershell

route print

```



The IPv4 Active Routes section was examined.



\#### Default Route



\*\*Findings:\*\*

\- Network destination: `0.0.0.0`

\- Netmask: `0.0.0.0`

\- Gateway: Local router (private address redacted)

\- Metric: `45`



\*\*Analysis:\*\*



The `0.0.0.0/0` route is the default route.



When Windows does not find a more specific matching route, it can use the default gateway to forward traffic toward other networks.



The route metric helps Windows compare applicable routes. A lower metric is generally preferred when comparing otherwise suitable routes.



\#### Local Network Route



\*\*Findings:\*\*

\- Network destination: `192.168.1.0`

\- Netmask: `255.255.255.0`

\- Route type: On-link

\- Metric: `301`



\*\*Analysis:\*\*



The destination and subnet mask represent the local network `192.168.1.0/24`.



The On-link designation means Windows considers this network directly reachable through the local network interface.



For IPv4 destinations on the local subnet, the computer can use ARP to discover the destination device's MAC address and communicate over the local network without sending the traffic to the default gateway.



The computer's individual interface address has been omitted from this public report.



\### 7. DNS Configuration Cross-Validation



\*\*Command executed:\*\*

```powershell

Get-DnsClientServerAddress

```



\*\*Findings:\*\*

\- The Wi-Fi interface was identified.

\- The IPv4 DNS server matched the DNS server previously observed using `ipconfig /all`.



\*\*Analysis:\*\*



Two separate Windows networking tools reported the same DNS configuration.



This cross-validation increased confidence that the DNS server information was correctly identified.



\### 8. Overall Findings



The investigation established that:



1\. DHCP was enabled on the active Wi-Fi adapter.

2\. The local router was configured as the computer's DNS server.

3\. A previously resolved domain record was present in the DNS cache.

4\. A fresh DNS lookup returned both IPv4 and IPv6 addresses.

5\. One returned IPv4 address matched the cached record.

6\. The default route directed traffic toward the local router.

7\. The local subnet was identified as an on-link network.

8\. DNS configuration was independently verified using two Windows commands.



No suspicious activity was established by these observations. This investigation focused on understanding normal DNS and routing behavior rather than conducting a comprehensive security assessment.



\### 9. Skills Practiced



\- DNS configuration analysis

\- DNS cache examination

\- DNS resolution analysis

\- IPv4 and IPv6 interpretation

\- Routing table analysis

\- Default gateway identification

\- Subnet and on-link route interpretation

\- Cross-validation of network configuration

\- PowerShell networking commands



\### 10. Project Progress



\- \[x] Task 001 — Network Configuration

\- \[x] Task 002 — Network Connectivity

\- \[x] Task 003 — DNS and Routing Investigation

\- \[ ] Task 004 — Active Network Connections

\- \[ ] Task 005 — Process and PID Investigation

\- \[ ] Task 006 — Final Findings and Analysis



\### 11. Scope and Limitations



This was an educational investigation conducted on a personal Windows workstation.



No production or third-party systems were intentionally tested.



Private network identifiers and individual interface addresses have been excluded from this public report.



The findings describe the observed network configuration and behavior at the time of investigation.

