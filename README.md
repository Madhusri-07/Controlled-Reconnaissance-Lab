# Linux, Security Tools & Reconnaissance
## Controlled Reconnaissance Lab

**Prepared by:** S. Madhusri  
**Program:** B.E. Cyber Security, Mahendra Engineering College  
**Module:** Linux, Security Tools & Reconnaissance — Codomax Digital Solutions  
**Practical period:** 15–19 December 2026

### 1. Objective and scope

This project demonstrates Linux fundamentals, passive and active reconnaissance, DNS and domain information gathering, network enumeration, HTTP traffic analysis, and web application security assessment using a controlled environment. Active testing was restricted to my own loopback HTTP servers at `127.0.0.1:8000`. Public DNS and WHOIS information was collected for the reserved example domain `example.com`. No external host was actively scanned.

### 2. Lab environment

| Component | Purpose |
|---|---|
| Ubuntu 24.04 LTS in VMware Workstation | Linux practice, local HTTP server, Nmap, Wireshark and ZAP |
| Python HTTP server (Ubuntu: 3.12.3) | Controlled local test target |
| Windows host with Python 3.10.11 | Separate local HTTP target for Burp Suite |
| Nmap | Host discovery, port and service identification |
| Wireshark | Loopback packet capture and HTTP analysis |
| Burp Suite Community Edition | HTTP proxy and manual request replay |
| ZAP 2.17.1 | Automated local web assessment and report export |

The test servers were bound to loopback. The Windows and Ubuntu servers were separate instances, not a single shared server.

### 3. Linux fundamentals

| Practical | Commands used or practiced | Observation |
|---|---|---|
| Environment | `whoami`, `pwd`, `cat /etc/os-release` | Ubuntu environment and current user identified |
| Files and directories | `mkdir`, `cd`, `touch`, `ls -l`, `echo`, `cat` | Created a working directory and text file |
| Permissions | `chmod 600 notes.txt`, `ls -l` | File permissions restricted to owner read/write |
| Users and groups | `whoami`, `id`, `groups`, `getent passwd` | User identity and group membership inspected |
| Processes | `ps`, `top` | Reviewed running processes and resource use |
| Security basics | `sudo ufw status`, `ss -tuln`, `ls -l /etc/passwd /etc/shadow` | Observed inactive UFW, listening sockets and account-file permissions |

An inactive UFW status is a configuration observation, not by itself evidence of an exploitable vulnerability. The lab used loopback binding to restrict access.

**Evidence:** [Environment](evidence/01-linux-environment.webp) · [Files](evidence/02-files-directories.webp) · [Permissions](evidence/03-file-permissions.webp) · [Users/groups](evidence/04-users-groups.webp) · [Processes](evidence/05-process-monitoring.webp) · [Security basics](evidence/06-security-basics.webp)

### 4. Reconnaissance and DNS

**Passive reconnaissance** gathers existing public information without directly probing the target system. WHOIS provides registration data; DNS records help identify addressing and name servers. DNS queries may generate traffic to resolvers or authoritative infrastructure, so they are not necessarily completely passive.

**Active reconnaissance** directly interacts with the authorized target. The Nmap exercises below were performed only against the local test server.

```bash
dig example.com A +short
dig example.com AAAA +short
dig example.com NS +short
whois example.com
```

The DNS queries returned IPv4, IPv6 and name-server records. WHOIS showed that example.com is a reserved example domain and exposed public registration information. DNS answers may change over time.

**Evidence:** [DNS lookup](evidence/07-dns-lookup.webp) · [WHOIS lookup](evidence/08-whois.webp)

### 5. Controlled lab setup and Nmap enumeration

The Ubuntu test server was started from the lab directory:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory lab-web
```

The local server was accessed at `http://127.0.0.1:8000/`. The following Nmap checks were performed:

```bash
nmap -sn 127.0.0.1
nmap -sT -sV -p 8000 127.0.0.1
```

| Test condition | Observed result |
|---|---|
| Host discovery | Local host up |
| Server stopped | TCP port 8000 closed |
| Server running | TCP port 8000 open, HTTP, SimpleHTTPServer 0.6 (Python 3.12.3) |

The comparison demonstrates that port state changes according to whether a service is listening.

**Evidence:** [HTTP server](evidence/09-local-http-server.webp) · [Closed port](evidence/10-nmap-closed.webp) · [Open port](evidence/11-nmap-open.webp)

### 6. Wireshark — HTTP traffic analysis

I captured traffic on Ubuntu's loopback interface (`lo`) with the capture filter `tcp port 8000` and display filter `http`. The capture showed readable HTTP request headers and response status codes, including 200 OK, 404 for a missing favicon, and 304 Not Modified. These status codes describe HTTP behavior and are not inherently security vulnerabilities.

The screenshot records 26,242 captured packets, 5,302 matching the display filter, and zero reported drops.

![Wireshark HTTP capture](evidence/12-wireshark-http.webp)

### 7. Burp Suite — HTTP proxy and manual analysis

Burp Suite Community Edition was installed on Windows. The bundled browser was blocked by an application-control policy, so I used the already available curl client for the authorized localhost HTTP request. Port 8080 was occupied by another service; Burp's listener was configured on loopback port 8081.

```powershell
curl.exe -si -x http://127.0.0.1:8081 http://127.0.0.1:8000/
```

The local Windows Python server returned `HTTP/1.0 200 OK` and the response body "Controlled Reconnaissance Lab". Burp HTTP history recorded two successful GET requests. I sent a request to Repeater and received another successful response, demonstrating manual replay and inspection of HTTP headers.

**Evidence:** [HTTP history](evidence/13-burp-http-history.webp) · [Repeater](evidence/14-burp-repeater.webp)

### 8. ZAP — web application security assessment

ZAP was installed inside the Ubuntu VM after Windows application control blocked its executable. I started a separate local Python HTTP server inside the `zap-lab` directory and performed an automated assessment of the authorized address `http://127.0.0.1:8000`.

![Completed ZAP assessment](evidence/16-zap-scan-results.webp)

The generated report includes four distinct alert types. All four were identified by passive scanning rules during the assessment.

| Risk | Alert types |
|---|---:|
| High | 0 |
| Medium | 2 |
| Low | 2 |
| Informational | 0 |
| **Total** | **4** |

| Finding | Risk | Why it matters | Recommended mitigation |
|---|---|---|---|
| Content Security Policy (CSP) Header Not Set | Medium | Missing browser restrictions on allowed content sources | Configure a CSP appropriate to the application |
| Missing Anti-clickjacking Header | Medium | Page may be frameable without a protective policy | Configure CSP frame-ancestors or suitable X-Frame-Options |
| Server Leaks Version Information via Server HTTP Response Header Field | Low | Exposes software identification details | Minimize unnecessary server version disclosure |
| X-Content-Type-Options Header Missing | Low | Browser MIME-sniffing protections are absent | Set X-Content-Type-Options: nosniff |

The alerts are observations of security configuration, not evidence of a successful exploit. No high-risk alerts were reported; this is not proof of security. The report also contains diagnostic errors/warnings and network failures, which limit scan coverage. Mitigations are recommendations and were not implemented or retested in this exercise.

**Evidence:** [Local ZAP target](evidence/15-zap-local-server.webp) · [ZAP results](evidence/16-zap-scan-results.webp) · [Original ZAP assessment report (PDF)](Madhusri_ZAP_Report.pdf)

### 9. Challenges and resolutions

- Package installation and Java setup took additional time in Ubuntu; installation was completed before running ZAP.
- Windows application control prevented the launch of Burp's embedded browser and ZAP. Burp testing continued through the local HTTP client, and ZAP was run in the Ubuntu VM. 
- The default Burp proxy port was already occupied; a separate loopback listener on port 8081 resolved the conflict.
- Wireshark packet filtering made it easier to distinguish HTTP traffic from the full TCP capture.

### 10. Conclusion

The lab demonstrated how Linux system fundamentals, DNS/WHOIS research, network enumeration, packet capture, HTTP interception and web security assessment complement one another. Nmap identified an active local HTTP service, Wireshark displayed its network traffic, Burp enabled request inspection and replay, and ZAP reported four security-header and information-disclosure alert types. The project emphasizes authorization, controlled testing, evidence-based reporting, and practical remediation recommendations.

### References

- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [Nmap documentation](https://nmap.org/book/man.html)
- [Wireshark documentation](https://www.wireshark.org/docs/)
- [PortSwigger Burp Suite documentation](https://portswigger.net/burp/documentation)
- [ZAP documentation](https://www.zaproxy.org/docs/)
- [IANA example domains](https://www.iana.org/help/example-domains)

### Repository contents

- `README.md` — project documentation and findings
- `evidence/` — 16 original screenshots of the practical exercises
- `Madhusri_ZAP_Report.pdf` — original nine-page generated ZAP report

The screenshots are historical evidence, not a live scan of another system.
