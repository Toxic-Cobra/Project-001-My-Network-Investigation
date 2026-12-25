\# Project 001 — Network Investigation



\## Task 002 — Network Connectivity



\## 1. Objective



The objective of this investigation was to examine network connectivity from a Windows workstation to its local gateway and external network destinations.



The investigation focused on understanding how devices communicate, testing connectivity using ICMP, examining DNS resolution, and tracing the network path to an external destination.



The goal was to develop practical network troubleshooting skills and understand how these techniques can support cybersecurity investigations.



\## 2. Tools and Commands Used



| Tool / Command | Purpose |

|---|---|

| PowerShell | Execute network investigation commands |

| `ipconfig` | Identify network configuration and default gateway |

| `ping` | Test network connectivity using ICMP |

| `nslookup` | Investigate DNS resolution |

| `tracert` | Examine the network path to a destination |



\## 3. Understanding ICMP and Ping



Ping is a network diagnostic command that tests communication between two devices.



It uses Internet Control Message Protocol (ICMP) to send Echo Requests and receive Echo Replies.



An Echo Request is sent by the source device, while an Echo Reply is returned by the destination when it responds.



Ping results can help identify:

\- Connectivity problems.

\- Packet loss.

\- Network latency.

\- Possible firewall restrictions.

\- Devices that are not responding.



A successful ping does not guarantee that all network services are functioning.



\## 4. Local Gateway Connectivity Test



\### Command Used



`ping \[default-gateway-IP]`



\### Objective



Determine whether the workstation could communicate with its local default gateway.



\### Results



| Measurement | Result |

|---|---|

| Packets sent | 4 |

| Packets received | 4 |

| Packets lost | 0 |

| Packet loss | 0% |



\### Analysis



The workstation successfully received responses to all four ICMP Echo Requests.



This indicates that communication between the workstation and its default gateway was functioning during the test.



The result provides evidence that the local network connection was working.



\## 5. External Connectivity Test



\### Command Used



`ping 8.8.8.8`



\### Objective



Determine whether the workstation could communicate with an external IP address outside its local network.



The destination was Google's public DNS server at 8.8.8.8.



\### Results



| Measurement | Result |

|---|---|

| Packets sent | 4 |

| Packets received | 4 |

| Packets lost | 0 |

| Packet loss | 0% |



\### Analysis



The workstation successfully received all four ICMP Echo Replies from the external destination.



This indicates that the workstation could communicate with an external IP address through its network gateway.



Combined with the successful local gateway test, this provides evidence that both local and external IP connectivity were functioning.



\## 6. DNS Investigation



\### Command Used



`nslookup google.com`



\### Objective



Investigate whether the workstation could resolve a domain name into IP addresses using DNS.



DNS (Domain Name System) translates human-readable domain names into IP addresses.



\### Results



The lookup returned the following information:



\*\*Domain:\*\* google.com



\*\*IPv6 address:\*\*

`2607:f8b0:4006:804::200e`



\*\*IPv4 address:\*\*

`142.250.217.142`



The response was labeled as a non-authoritative answer.



\### Analysis



The DNS lookup successfully returned both IPv4 and IPv6 addresses for google.com.



The IPv4 address was returned through an A record, while the IPv6 address was returned through an AAAA record.



A non-authoritative answer is a normal DNS response that can come from a recursive resolver or cached DNS information rather than directly from the domain's authoritative DNS server.



This result indicates that DNS resolution was functioning for this query.



\## 7. Traceroute Investigation



\### Command Used



`tracert 8.8.8.8`



\### Objective



Examine the network path between the workstation and Google's public DNS server.



Traceroute identifies intermediate network hops by sending probes with progressively increasing IP Time To Live (TTL) values.



Each responding hop can provide information about the routers forwarding traffic toward the destination.



\### Results



| Hop | Observation |

|---|---|

| 1 | Local DOCSIS gateway responded. |

| 2 | All three probes timed out. |

| 3 | Intermediate router responded. |

| 4 | Intermediate router responded. |

| 5 | Intermediate router responded. |

| 6 | Intermediate router responded. |

| 7 | Intermediate router responded. |

| 8 | Intermediate router responded. |

| 9 | Intermediate router responded. |

| 10 | Destination 8.8.8.8 reached successfully. |



\### Analysis



The first hop responded successfully, indicating that traffic was forwarded through the local gateway.



The second hop did not respond to the traceroute probes.



However, subsequent hops responded successfully, and the destination was reached at hop 10.



A timeout does not automatically indicate a network failure or malicious activity. Some routers filter or deprioritize diagnostic traffic.



The successful completion of the traceroute demonstrates that the destination was reachable through the discovered route during the investigation.



\## 8. Overall Findings



The investigation produced the following results:



| Investigation | Finding |

|---|---|

| Local gateway connectivity | Successful |

| External IP connectivity | Successful |

| DNS resolution | Successful |

| Traceroute | Destination reached in 10 hops |

| Packet loss during ping tests | 0% |



The workstation successfully communicated with its local gateway and an external IP destination.



DNS resolution also returned valid IPv4 and IPv6 addresses for google.com.



Traceroute identified multiple responding network hops before successfully reaching the destination.



One intermediate hop did not respond to diagnostic probes, but subsequent hops responded successfully.



\## 9. Security Analysis



The connectivity tests did not reveal an obvious connectivity problem during the investigation.



The successful ping tests and DNS lookup demonstrate that the workstation could communicate with its gateway and an external destination.



The traceroute also demonstrated that traffic could travel through multiple network devices to reach the intended destination.



From a cybersecurity perspective, these tools are useful for establishing baseline network behavior and identifying potential connectivity issues.



However, these tests do not establish that a network is secure.



Additional investigation would be necessary to identify suspicious connections, unauthorized services, malicious processes, or other security concerns.



\## 10. Key Takeaways



This investigation helped develop an understanding of:



\- ICMP and how ping works.

\- Echo Requests and Echo Replies.

\- Packet loss and latency.

\- Local versus external network connectivity.

\- DNS resolution.

\- IPv4 and IPv6 DNS records.

\- Network hops and routing.

\- TTL and traceroute.

\- Interpreting network diagnostic results.



\## 11. Skills Practiced



\- Windows PowerShell

\- Basic network troubleshooting

\- ICMP connectivity testing

\- DNS investigation

\- IPv4 and IPv6 fundamentals

\- Network routing concepts

\- Traceroute analysis

\- Technical documentation

\- Initial cybersecurity analysis



\## 12. Project Status



\- \[x] Task 001 — Network Configuration

\- \[x] Task 002 — Network Connectivity

\- \[ ] Task 003 — DNS and Routing Investigation

\- \[ ] Task 004 — Active Network Connections

\- \[ ] Task 005 — Process and PID Investigation

\- \[ ] Task 006 — Final Findings and Analysis



\## Disclaimer



This investigation was conducted on a personal Windows workstation for educational purposes.



Public documentation should exclude private network identifiers and unnecessary details about the user's network infrastructure.



No production systems or third-party networks were intentionally tested.

