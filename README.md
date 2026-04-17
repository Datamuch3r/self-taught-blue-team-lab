# Blue Team Honeypot Lab (OpenCanary + Sysmon)

## Overview
This is a self-directed cybersecurity lab where I built a basic blue-team environment using:

- Windows 10 VM with Sysmon
- Kali Linux with OpenCanary
- VirtualBox networking (Host-only + NAT)

The goal was to understand how defenders detect activity from both:
- Host-based logs (Sysmon)
- Network/service interaction logs (OpenCanary)

---

## Lab Architecture

Windows VM → Generates activity  
Kali VM → Captures honeypot interactions  

---

## What I Practiced

- Installing and configuring OpenCanary
- Debugging JSON config errors
- Fixing service binding issues (port 80)
- Troubleshooting VirtualBox networking
- Validating connectivity between VMs
- Analyzing logs from multiple sources

---

## Key Challenges I Solved

- Fixed JSON syntax errors in config files
- Resolved service not listening on ports
- Troubleshot network communication between VMs
- Learned difference between service running vs reachable
- Identified limitations of SMB honeypot behavior

---

## Example Detection Flow

1. Trigger activity from Windows:
   curl http://192.168.56.1

2. OpenCanary logs the interaction:
   - dst_port: 80
   - src_host: Windows VM IP

3. Sysmon logs process execution:
   - Event ID 1
   - curl.exe execution

---

## What I Learned

- Detection requires both host and network visibility
- Logs must be correlated to understand events
- Service availability does not guarantee reachability
- Troubleshooting is a core cybersecurity skill

---

## Future Improvements

- Add SSH honeypot (Cowrie)
- Forward logs into a SIEM
- Build alerting rules
- Simulate more realistic attack scenarios
