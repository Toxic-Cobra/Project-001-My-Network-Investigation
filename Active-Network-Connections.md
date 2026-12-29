\# Task 004 — Active Network Connections



\## Objective



Investigate active network connections and listening ports on a Windows computer. Identify the processes associated with network activity and examine their relationships to understand what applications and services are communicating over the network.



\## 1. Identify Active Network Connections



\*\*Command:\*\*



```powershell

netstat -ano

```



\*\*Purpose:\*\*



Displays active network connections and listening ports. The `-a` option displays all connections and listening ports, `-n` displays addresses and port numbers numerically, and `-o` displays the process ID (PID) associated with each connection.



\*\*Observations:\*\*



\- Identified TCP connections in the `LISTENING` and `ESTABLISHED` states.

\- Identified local listening ports and external connections using port 443.

\- Observed that multiple connections belonged to different application processes.



\## 2. Identify Processes Using PIDs



\*\*Command:\*\*



```powershell

Get-Process -Id 21168,4,2008

```



\*\*Purpose:\*\*



Identifies running processes using their process IDs.



\*\*Observations:\*\*



\- PID 21168: SpotifyLauncher

\- PID 4: System

\- PID 2008: Brave



This connected the network activity observed in `netstat` to recognizable applications and Windows processes.



\## 3. Investigate Application Connections



\*\*Command:\*\*



```powershell

Get-NetTCPConnection -OwningProcess 21168,2008 |

Format-Table LocalAddress,LocalPort,RemoteAddress,RemotePort,State,OwningProcess -AutoSize

```



\*\*Purpose:\*\*



Displays TCP connections associated with specific processes.



\*\*Observations:\*\*



\- Brave maintained multiple established connections to remote addresses using port 443.

\- SpotifyLauncher maintained an established external connection using port 443.

\- SpotifyLauncher also had a local loopback connection between two endpoints on the same computer.

\- Several sockets appeared in the `Bound` state.



\*\*Security Analysis:\*\*



Port 443 is commonly used for HTTPS communication. However, the port number alone does not identify the destination website or prove what information is being transmitted.



The loopback address `127.0.0.1` represents communication within the local computer rather than communication across the external network.



\## 4. Identify Listening Ports



\*\*Command:\*\*



```powershell

Get-NetTCPConnection -State Listen |

Format-Table LocalAddress,LocalPort,OwningProcess -AutoSize

```



\*\*Purpose:\*\*



Displays TCP ports currently listening for incoming connections and the process IDs responsible for them.



\*\*Observations:\*\*



\- Ports 135, 139, and 445 were present.

\- Multiple ports in the 49664–49669 range were listening.

\- Additional application-associated listening ports included 55839, 57621, 6646, and 5040.

\- Some services listened on `0.0.0.0` or `::`, indicating that they were bound to applicable IPv4 or IPv6 interfaces.



\*\*Security Analysis:\*\*



Ports 135, 139, and 445 are commonly associated with Windows networking and system services. Their presence is not automatically suspicious.



A listening port does not necessarily mean that the service is accessible from the internet. Firewall rules and network configuration influence accessibility.



\## 5. Identify Processes Associated With Listening Ports



\*\*Command:\*\*



```powershell

Get-NetTCPConnection -State Listen |

Select-Object -ExpandProperty OwningProcess -Unique |

ForEach-Object {

&#x20;   Get-Process -Id $\_ -ErrorAction SilentlyContinue |

&#x20;   Select-Object Id, ProcessName

} |

Format-Table -AutoSize

```



\*\*Purpose:\*\*



Maps the process IDs associated with listening ports to their process names.



\*\*Observations:\*\*



Identified Windows processes and applications, including:



\- `services`

\- `spoolsv`

\- `svchost`

\- `wininit`

\- `lsass`

\- `System`

\- `Spotify`

\- `SpotifyLauncher`

\- `OneDrive.Sync.Service`

\- `MMSSHOST`



This helped distinguish Windows system processes from recognizable application processes.



\## 6. Investigate MMSSHOST.exe



\*\*Purpose:\*\*



Investigate a process associated with one of the listening ports whose identity required additional verification.



\*\*Commands:\*\*



```powershell

Get-CimInstance Win32\_Process -Filter "ProcessId = 6404" |

Select-Object ProcessId, ParentProcessId, Name

```



```powershell

Get-Process -Id 4824 |

Select-Object Id, ProcessName, Path |

Format-List

```



\*\*Observations:\*\*



\- Process name: `MMSSHOST.exe`

\- PID: 6404

\- Parent PID: 4824

\- Parent process: `mfemms`

\- Parent process identified as McAfee Service Controller.

\- McAfee-related Windows services were also present on the system.



The McAfee Service Controller executable was identified at:



`C:\\Program Files\\Common Files\\McAfee\\SystemCore\\mfemms.exe`



\*\*Security Analysis:\*\*



The parent-child relationship strongly suggests that `MMSSHOST.exe` is associated with McAfee software.



However, the executable path and digital signature of `MMSSHOST.exe` could not be verified during this investigation. Therefore, its legitimacy was not conclusively established.



\## 7. Key Findings



1\. Multiple applications maintained active TCP connections to remote endpoints.

2\. Brave and SpotifyLauncher were identified as owners of observed external connections.

3\. Local loopback communication was observed, demonstrating communication between processes on the same computer.

4\. Several Windows networking and RPC-related listening ports were identified.

5\. Process IDs made it possible to associate network activity with running applications and system processes.

6\. The investigation demonstrated how parent-child process relationships can provide additional context when identifying unfamiliar processes.



\## 8. Conclusion



This investigation demonstrated how Windows networking commands and PowerShell can be used to examine active connections, listening ports, and process ownership.



By correlating network connections with process IDs and investigating unfamiliar processes, it is possible to develop a better understanding of which applications and services are using network resources.



No confirmed malicious activity was identified during this investigation. However, not every process was fully verified, and the findings represent observations from the time the investigation was performed.



\## Tools Used



\- Windows PowerShell

\- `netstat`

\- `Get-NetTCPConnection`

\- `Get-Process`

\- `Get-CimInstance`

\- `Get-Service`

\- `Get-ChildItem`

