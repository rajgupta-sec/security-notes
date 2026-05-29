# Security findings - RAJ 
## May 29, 2026 - scanme.nmap.org


### Nmap Scan
- Port 22 open - SSH
- Port 80 open -HTTP (Apache 2.4.7)
- Port 9929 open - nping-echo
- Port 31337 open - elite


### Nikto Scan 
- server: Apache/2.4.7 Ubuntu
- Missing X-Frame-Options header
- Clickjacking vulnerability present
