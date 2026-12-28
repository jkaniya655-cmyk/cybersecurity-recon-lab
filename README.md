# cybersecurity-recon-lab
# Linux, Security Tools and Reconnaissance Lab

**Name:** Kaniya J

## Aim
To learn Linux basics and safely practise reconnaissance and security tools.

## What I did
| Step | Work | Screenshot |
|---|---|---|
| 1 | Installed Ubuntu using WSL | - |
| 2 | Created a folder and file | step2-commands |
| 3 | Changed file permissions with chmod | step3-permissions |
| 4 | Checked users, groups and processes | step4-processes |
| 5 | Passive recon with whois and dig | step5-lookup |
| 6 | Scanned my own computer with Nmap | step6-nmap |
| 7 | Viewed DNS packets in Wireshark | step7-wireshark |
| 8 | Viewed a request and response in Burp Suite | step8-burp |
| 9 | Scanned my local practice site with ZAP | step9-zap |

## Findings
- Nmap showed port 8000 open, running a Python web server.
- Wireshark showed DNS queries and responses.
- ZAP reported warnings on my practice site (see screenshot).

## Safety measures
- Add security headers to websites.
- Close ports that are not needed.
- Use HTTPS and keep software updated.

## Ethics
I scanned only my own computer. For other sites, I only viewed public information or a normal page.
