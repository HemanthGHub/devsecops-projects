# Windows 7 Vulnerability Assessment using Nmap

## Objective
Assess a Windows 7 lab virtual machine from Kali Linux using Nmap, record the findings and recommend fixes.

> This was a lab exercise on a virtual machine. The vulnerability check was done with Nmap scripts only. No exploitation was performed. IP and MAC addresses are hidden in the screenshots and replaced with `<TARGET-IP>` in the commands.

## Lab Setup
| Item | Details |
|------|---------|
| Assessment machine | Kali Linux (virtual machine) |
| Target | Windows 7 Home Basic, build 7600 (Oracle VirtualBox) |
| Tool | Nmap 7.991, Nmap Scripting Engine (NSE) |

## Commands Used
| Step | Command | Purpose |
|------|---------|---------|
| 1 | `ping <TARGET-IP>` | Check connectivity |
| 2 | `sudo nmap -Pn <TARGET-IP>` | Scan the 1,000 most common TCP ports |
| 3 | `sudo nmap -sS -p- -Pn <TARGET-IP>` | SYN scan of all TCP ports |
| 4 | `sudo nmap -sV -sC -Pn <TARGET-IP>` | Service versions and default scripts |
| 5 | `sudo nmap -O -Pn <TARGET-IP>` | OS detection |
| 6 | `sudo nmap --script smb-protocols <TARGET-IP>` | List SMB versions |
| 7 | `sudo nmap --script smb-security-mode <TARGET-IP>` | Check SMB security settings |
| 8 | `sudo nmap --script smb-vuln-ms17-010 <TARGET-IP>` | Check for MS17-010 |
| 9 | `sudo nmap --script rdp-enum-encryption <TARGET-IP>` | Check RDP encryption |
| 10 | `sudo nmap --script http-title,http-methods <TARGET-IP>` | Check web services |

## Open Ports
The full scan found 3 open TCP ports. The other 65,532 were filtered (no response).

| Port | Service | Detected as |
|------|---------|-------------|
| 135/tcp | msrpc | Microsoft Windows RPC |
| 139/tcp | netbios-ssn | Microsoft Windows netbios-ssn |
| 445/tcp | microsoft-ds | Windows 7 Home Basic 7600 microsoft-ds |

## Findings
Severity is my own rating for this report.

| # | Finding | Severity | Recommendation |
|---|---------|----------|----------------|
| 1 | **MS17-010 (CVE-2017-0143):** Nmap reported the target as VULNERABLE to remote code execution in SMBv1 (Nmap risk factor: HIGH) | Critical | Install the Microsoft MS17-010 update, disable SMBv1, block port 445 from untrusted networks, then scan again |
| 2 | **Unsupported operating system:** Windows 7 has reached end of support | High | Upgrade to a supported version of Windows |
| 3 | **SMBv1 enabled** (NT LM 0.12), along with SMB 2.0.2 and 2.1 | High | Disable SMBv1 |
| 4 | **SMB signing not enforced:** the SMB security mode check reported signing as disabled; for SMB 2.1 it is enabled but not required | Medium | Require SMB signing |
| 5 | **Guest account in SMB check:** `smb-security-mode` reported `account_used: guest` | Medium (needs review) | Disable guest access if it is not needed |
| 6 | **Windows networking services exposed** (ports 135, 139, 445) | Medium (exposure) | Allow only trusted systems through the firewall and disable unused services |

## Checks with No Findings
- **RDP:** port 3389 was not reported open and the script returned no result. No RDP weakness was confirmed.
- **HTTP:** the scan did not report a web service as open and the scripts returned no result.

## Screenshots

### 1. Target machine
![Target virtual machine](01-target-vm.png)

### 2. Connectivity from Kali
![Ping test](02-connectivity.png)

### 3. Initial scan
![Initial scan](03-initial-scan.png)

### 4. Full TCP port scan
![Full port scan](04-full-port-scan.png)

### 5. Service detection and default scripts
![Service detection](05-service-detection.png)

### 6. OS detection
Nmap warned that this result may be unreliable because it could not find a closed port. It suggested Windows Embedded Standard 7 or Windows Phone. The Windows 7 Home Basic result comes from the SMB checks in step 5.

![OS detection](06-os-detection.png)

### 7. SMB protocols
![SMB protocols](07-smb-protocols.png)

### 8. SMB security mode
![SMB security mode](08-smb-security-mode.png)

### 9. MS17-010 check
![MS17-010 result](09-ms17-010.png)

### 10. RDP check
![RDP check](10-rdp-check.png)

### 11. HTTP check
![HTTP check](11-http-check.png)

## What I Learned
- How to move from host connectivity to port, service, OS and script scans
- The difference between an open service and a reported vulnerability
- To compare results from more than one check, because OS detection alone can be unreliable
- To report only what the scan output supports
