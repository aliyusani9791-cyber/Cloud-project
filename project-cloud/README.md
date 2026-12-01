# Project Cloud

A hands-on cloud support and sysadmin lab. I built a Linux web server twice, first on my own laptop with VirtualBox and then on AWS EC2. Then I broke it on purpose, diagnosed each problem, and fixed it.

The goal is to practise what a Cloud Support Associate does every day: work out why a website, a login or a server isn't working, and fix it.

**Author:** Muhammad Sani, customer support professional moving into cloud support ([LinkedIn](https://www.linkedin.com/in/aliyu-muhammad-sani-94b786380))

---

## What I built

### Lab 1: VirtualBox (on my laptop)
- Ubuntu Server 26.04.1 LTS running in a VirtualBox virtual machine
- Nginx web server serving my own portfolio page
- UFW firewall with only SSH (22) and HTTP (80) open
- VirtualBox NAT with port forwarding (2222 to 22 for SSH, 8080 to 80 for the web)
- SSH from Windows PowerShell, and `scp` to deploy files

### Lab 2: AWS (the same lab in the cloud)
- Ubuntu Server on an EC2 instance in `eu-north-1` (Stockholm)
- Security Group instead of UFW (SSH limited to my own IP, HTTP open to the world)
- Key pair (`.pem`) login instead of a password
- CloudWatch CPU alarm that emails me through an SNS topic
- EBS volume snapshot and resize

---

## Skills practised

| Area | What I did |
| --- | --- |
| Linux | `systemctl`, `apt`, `ufw`, `df`, `du`, `htop`, `journalctl`, file permissions |
| Web servers | Installed and managed Nginx, deployed a page to `/var/www/html` |
| Networking | Ports, firewalls, NAT, port forwarding, SSH, public vs private IPs, DNS basics |
| AWS | EC2, Security Groups, key pairs, CloudWatch, SNS, EBS, IAM (read only) |
| Troubleshooting | Reading logs and status codes, separating service, firewall and network problems |

---

## Incident log

Every problem I hit or created, written as **Issue, Symptoms, Diagnosis, Fix**.
Full write-ups are in [incidents.md](incidents.md).

**VirtualBox lab**
1. Website down because Nginx was stopped
2. Website hanging because the firewall blocked port 80
3. SSH connection reset after a VM restart
4. "No space left on device" on a disk that was not full

**AWS lab**
5. Website timing out because the Security Group had no HTTP rule
6. Could not SSH into EC2 (key file, username and IP mistakes)
7. Public IP changed after a stop and start
8. CPU spike caught by a CloudWatch alarm
9. Disk running low, fixed with a snapshot and EBS resize
10. IAM console access blocked by an organization policy
11. `sudo` refused because I typed a Linux command in a Windows window

---

## Page served by the server

The page in [`index.html`](index.html) is served by Nginx on both labs.

---

## What I learned

- A healthy server with an unreachable site usually means the problem is outside it, in a firewall or Security Group.
- "Connection refused" (instant) and "timed out" (hangs) point to different causes.
- Always check which machine a command is running on before running it.
- Never put keys, account IDs or passwords on GitHub.

## What's next

- Cron jobs and backups
- SSH hardening
- Docker
- AWS Cloud Practitioner certification
