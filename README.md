# Secure Server

## Blogs
Blog pages on how to setup a secure server (german)
- https://blog.viertelwissen.de/page/1/
- https://blog.viertelwissen.de/page/2/
- https://blog.viertelwissen.de/page/3/

## Skills
- https://github.com/github/awesome-copilot/tree/main/skills
- https://github.com/anthropics/skills

## Topcis
Firewall and Access Management
- configure firewall to only allow necessary ports (ufw)
- manage access of what apps can do (apparmour/sellinux)

User, login
- non-root user with sudo privledges
- block failed login attempts fail2ban
- two-factor identification 
- ssh login only via key

Login and credentials
- keep credentials save (.env.secrets)

OS and Updates
- keep OS and tools up-to-date
- Unattendedupdate
- remove unused programs to decrease attach surface

Monitoring
- Montor systemd logs via journalctl (viewer: qjournalctl Journalviewer, tail,  grafana loki)
- trace network traffic (snort)

Physical
- Restrict physical access to server
- segmenting network 

Scanning
- security scans

Data and Encryption
- strong encryption
- regular Backups 

Certification and Audits
- CIS Benchmarks
- ISO 27001
- NIST Cybersecurity
- SOC 2 type 2
- track system changes for audits (audittrail, auditd)
