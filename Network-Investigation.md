\# Project 001 — Network Investigation



\## Task 001 — Network Configuration



\*\*Objective:\*\* Examine a Windows workstation's network configuration, identify its active network interfaces, and understand how its network settings affect communication.



\*\*Command Executed:\*\*

```powershell

ipconfig /all

```



\*Note: IP addresses used in this public portfolio document are reserved documentation examples. They do not represent the workstation's actual network configuration.\*



\---



\## 1. Network Adapter Identification



The active network adapter connecting the workstation to its regular network was identified as:



\- \*\*Adapter:\*\* Realtek RTL8821CE 802.11ac PCIe Adapter

\- \*\*Interface:\*\* Wi-Fi



The workstation also had other network interfaces, including Ethernet and virtual adapters.



The Wi-Fi adapter was connected, while other observed adapters were disconnected or used for virtual networking.



\*\*Why this matters:\*\*



Identifying active and inactive network adapters helps analysts understand how a workstation connects to a network. It also helps distinguish physical network connections from virtual interfaces.



\## 2. Network Configuration



The active Wi-Fi adapter had an assigned IPv4 address, subnet mask, default gateway, and DNS server.



This indicates that the adapter had an active network configuration.



The following documentation addresses are used for demonstration:



| Network setting | Example value |

|---|---|

| IPv4 address | 192.0.2.94 |

| Subnet mask | 255.255.255.0 |

| Network address | 192.0.2.0 |

| Default gateway | 192.0.2.1 |

| DNS server | 192.0.2.1 |

| DHCP enabled | Yes |



\### IPv4 Address



An IPv4 address identifies a device on an IP network.



Other devices on the same local network can use this address to communicate with the workstation, subject to firewall rules and network configuration.



The word \*\*Preferred\*\* in Windows means that Windows considers the address usable and preferred for that network interface.



\### Subnet Mask



A subnet mask tells a computer which portion of an IP address identifies the network and which portion identifies an individual device.



Example:



\- IPv4 address: `192.0.2.94`

\- Subnet mask: `255.255.255.0`



This gives us:



\- Network address: `192.0.2.0`

\- Workstation address: `192.0.2.94`

\- Typical usable device addresses: `192.0.2.1` through `192.0.2.254`

\- Broadcast address: `192.0.2.255`



When investigating a device, analysts need to understand which IP addresses belong to its local subnet.



For example, if another device has the address `192.0.2.50` with the same subnet mask, it belongs to the same IP subnet as the workstation.



However, a device with the address `192.0.3.50` and the same subnet mask belongs to a different subnet.



\*\*Why this matters:\*\*



Understanding subnet boundaries helps analysts determine whether traffic should be sent directly to another local device or forwarded through the default gateway.



\### Default Gateway



The default gateway is the device a computer sends traffic to when the destination is outside its directly connected network.



In most home networks, the default gateway is the router.



For example, if the workstation wants to communicate with a website outside its local subnet, it sends the traffic to its default gateway.



\*\*Why this matters:\*\*



If a computer can communicate with local devices but cannot reach external networks, checking the default gateway is one of the first troubleshooting steps.



\---



\## 3. Network Connectivity Investigation



\### Scenario



A user reports that their workstation can access other devices on the local network but cannot access websites.



As an analyst, I would investigate whether the problem involves local connectivity, external network connectivity, or DNS resolution.



\### Commands to Execute



\*\*Test 1 — Ping the default gateway\*\*



```powershell

ping 192.0.2.1

```



This tests whether the workstation can communicate with its default gateway.



\*\*Test 2 — Ping an external IP address\*\*



```powershell

ping 8.8.8.8

```



This tests whether the workstation can reach an external IP address without relying on DNS name resolution.



\*\*Test 3 — Perform a DNS lookup\*\*



```powershell

nslookup google.com

```



This tests whether the workstation can resolve a domain name into an IP address.



\### Interpreting Results



| Test | Result | Possible interpretation |

|---|---|---|

| Ping gateway | Fails | Possible local network or gateway connectivity issue |

| Ping gateway | Works | Workstation can reach its gateway |

| Ping 8.8.8.8 | Works | External IP connectivity is working |

| Ping 8.8.8.8 | Fails | Possible routing, firewall, or connectivity issue |

| DNS lookup | Fails | Possible DNS resolution issue |



These tests are not definitive on their own. Some systems block ICMP ping requests, so a failed ping does not automatically prove that a device or network is unavailable.



\*\*Security value:\*\*



These tests help analysts narrow down where a communication problem may be occurring instead of randomly changing network settings.



\---



\## 4. DNS Investigation



DNS stands for \*\*Domain Name System\*\*.



DNS translates domain names into IP addresses, allowing computers to locate services using names instead of requiring users to remember numerical IP addresses.



For example, when a user visits a website, their computer typically performs a DNS lookup to determine the IP address associated with that domain.



\### DNS Investigations Can Help Analysts Identify:



\*\*Suspicious domain lookups\*\*



Example:



```text

xj29dkf93k.example

```



Unexpected or unusual domain lookups may deserve investigation, especially when associated with suspicious processes or repeated activity.



\*\*Connections to malicious domains\*\*



Example:



```text

malicious-example.test

```



Security analysts investigate connections to known malicious domains to determine whether a workstation may be communicating with suspicious infrastructure.



\*\*Unexpected DNS servers\*\*



An unexpected DNS server may indicate an unauthorized network configuration change, a different network environment, or potentially malicious activity.



\*\*Potential DNS manipulation\*\*



Example documentation-only results:



Expected result:



```text

documentation-only.example → 203.0.113.10

```



Unexpected result:



```text

documentation-only.example → 198.51.100.25

```



If a legitimate domain unexpectedly resolves to a different IP address, an analyst may investigate whether DNS configuration or resolution has been manipulated.



These IP addresses are reserved for documentation and are not actual infrastructure associated with a real organization.



\*\*Security value:\*\*



DNS investigations can help identify suspicious domain activity, unexpected DNS configurations, and potential attempts to redirect users to unintended destinations.



\---



\## 5. DHCP Investigation



DHCP stands for \*\*Dynamic Host Configuration Protocol\*\*.



DHCP automatically provides devices with network configuration information, including:



\- IP address

\- Subnet mask

\- Default gateway

\- DNS server



The workstation's configuration showed:



```text

DHCP Enabled: Yes

```



This indicates that the network interface was configured to obtain its IP configuration automatically through DHCP.



\### DHCPv6 Identifiers



The `ipconfig /all` output can also display identifiers associated with DHCPv6:



\- \*\*IAID — Identity Association Identifier:\*\* Helps identify an address or configuration assignment associated with a network interface.

\- \*\*DUID — DHCP Unique Identifier:\*\* Identifies a DHCPv6 client or server.



These identifiers are associated with DHCPv6 and should not be confused with the IPv4 DHCP setting.



\*\*Security value:\*\*



DHCP information helps analysts understand how devices receive network configuration and investigate unexpected changes to network settings.



\---



\## 6. MAC Address Investigation



MAC stands for \*\*Media Access Control\*\*.



A MAC address is a hardware or software-assigned identifier associated with a network interface.



MAC addresses can help analysts:



\- Identify devices on a local network.

\- Investigate unauthorized devices.

\- Understand network access-control rules.

\- Correlate network activity with a particular interface.



MAC addresses can also be randomized or spoofed, so they should not be treated as permanent proof of a device's identity.



\*\*Security value:\*\*



MAC address information can help analysts investigate devices communicating on a local network and understand which network interfaces are involved.



\---



\## 7. Overall Analysis



\### What do these findings tell me about this workstation?



The workstation has multiple network adapters, including physical and virtual interfaces.



The Wi-Fi adapter is connected to the regular network and has an active IPv4 configuration, including a subnet mask, default gateway, DNS server, and DHCP configuration.



Other observed adapters were disconnected or used for virtual networking purposes.



The investigation helped establish how the workstation connects to its network and how it receives the information needed to communicate with other devices and external networks.



\### Potential Security Observations



No obvious issue was identified from the network configuration reviewed.



However, this does not establish that the workstation is secure. Further investigation would be necessary to evaluate active connections, running processes, DNS activity, firewall settings, and other security indicators.



\---



\## 8. Knowledge Check



\### Question 1: If your computer has IP address 192.0.2.94, what does the subnet mask help your computer determine?



The subnet mask helps the computer determine:



\- Which portion of an IP address identifies the network.

\- Which portion identifies the individual device.

\- Whether a destination IP is on the local subnet or whether traffic should be sent to the default gateway.



Example:



| Device | IP address | Subnet mask |

|---|---|---|

| Workstation | 192.0.2.94 | 255.255.255.0 |

| Another computer | 192.0.2.50 | 255.255.255.0 |

| Another device | 192.0.3.50 | 255.255.255.0 |



The first two devices belong to the same subnet. The third belongs to a different subnet.



The subnet mask does not identify a device's port. It helps determine network boundaries.



\### Question 2: If you visit a website outside your local network, what role does 192.0.2.1 play?



The default gateway is responsible for forwarding traffic toward destinations outside the local network.



1\. The computer determines that the destination is not on its local subnet.

2\. The computer sends the traffic to its default gateway, `192.0.2.1`.

3\. The router forwards the traffic toward the destination.

4\. The response eventually makes its way back to the computer.



\### Question 3: What is the difference between DNS and DHCP?



\- DNS helps your computer find other systems by translating domain names into IP addresses.

\- DHCP helps your computer configure itself to communicate by automatically providing network settings.



\---



\## 9. Networking Concepts Learned



\### Local Network vs. Local Subnet



\*\*Local network:\*\* A broader term for the network a device is connected to. It can include multiple subnets, devices, switches, routers, and other network equipment.



\*\*Local subnet:\*\* A specific IP range within a network. It determines which IP addresses a computer considers directly reachable without sending traffic through its default gateway.



Understanding this distinction is important when investigating network communication and determining where traffic should be routed.



\---



\## 10. Skills and Tools Practiced



\*\*Tools:\*\*

\- Windows PowerShell

\- `ipconfig /all`

\- `ping`

\- `nslookup`



\*\*Concepts:\*\*

\- Network adapters

\- IPv4 addressing

\- Subnet masks

\- Default gateways

\- DNS

\- DHCP

\- MAC addresses

\- Local networks and subnets

\- Basic network troubleshooting

\- Initial network security analysis



\*\*Project Status:\*\* Task 001 — Network Configuration completed.

