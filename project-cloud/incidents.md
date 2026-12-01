# Incident log

Each entry follows the same format: **Issue, Symptoms, Diagnosis, Fix**.
Screenshots for each incident go in the `screenshots/` folder.

---

# Lab 1: VirtualBox

## 1. Website down: Nginx stopped

- **Issue:** The website would not load.
- **Symptoms:** The browser showed "connection refused" straight away on port 8080.
- **Diagnosis:** The service was not running.
  ```
  systemctl status nginx --no-pager
  ```
  It showed `inactive (dead)`. `curl localhost` also failed.
- **Fix:**
  ```
  sudo systemctl start nginx
  ```
- **Lesson:** A stopped service gives an instant refusal.

## 2. Website hangs: firewall blocking port 80

- **Issue:** The page timed out instead of refusing the connection.
- **Symptoms:** The browser hung. Nginx looked healthy, and `curl localhost` worked from inside the server.
- **Diagnosis:** The service was fine, so I checked the firewall and found no rule for port 80.
  ```
  sudo ufw status
  ```
- **Fix:**
  ```
  sudo ufw allow 80/tcp
  ```
- **Lesson:** A hang with a healthy server points to a firewall.

## 3. SSH connection reset

- **Issue:** I could not log in from PowerShell.
- **Symptoms:** `kex_exchange_identification: Connection reset`
- **Diagnosis:** The web port forward worked, so the network path was fine. `systemctl status ssh` showed the service inactive, but `ssh.socket` was active. Ubuntu starts SSH on demand through the socket.
- **Fix:**
  ```
  sudo systemctl restart ssh.socket
  ```
- **Lesson:** "Inactive" is not always a problem. Check the socket as well.

## 4. "No space left on device" on a disk that was not full

- **Issue:** Creating a 2 GB test file failed.
- **Symptoms:** `fallocate failed: No space left on device`, even though the main disk was about 15% used.
- **Diagnosis:** Each mounted filesystem has its own limit, so I checked the path that was failing.
  ```
  df -h /tmp
  df -h /
  ```
- **Fix:** Created the file on the main disk instead, then deleted it.
  ```
  fallocate -l 2G ~/big.file
  rm ~/big.file
  ```
- **Lesson:** Check `df -h` for the specific path that is failing.

---

# Lab 2: AWS

## 5. Website timing out: Security Group had no HTTP rule

- **Issue:** `http://<public-ip>` would not load.
- **Symptoms:** The browser hung and timed out. Nginx was running and `curl localhost` worked on the server.
- **Diagnosis:** The server was healthy, so I checked the Security Group. It had SSH and HTTPS rules but nothing for port 80.
- **Fix:** Added an inbound rule: type HTTP, port 80, source `0.0.0.0/0`.
- **Lesson:** The Security Group is the AWS version of the firewall. Port 80 is open to everyone because it is a public website. SSH (port 22) stays limited to my own IP.

## 6. Could not SSH into EC2

- **Issue:** `ssh` to the new instance failed.
- **Symptoms:**
  - `Identity file ... not accessible: No such file or directory`
  - `Could not resolve hostname`
  - `Connection timed out`
- **Diagnosis:** Several separate mistakes:
  - I was in the wrong folder, so the `.pem` file was not found.
  - The file name had a typo.
  - The username was in capitals (Linux is case-sensitive: it must be `ubuntu`).
  - The IP address was incomplete.
  - The Security Group SSH rule had to be set to **My IP**.
- **Fix:**
  ```
  cd $HOME\Downloads
  icacls "project-cloud.pem" /inheritance:r
  icacls "project-cloud.pem" /grant:r "$($env:USERNAME):R"
  ssh -i "project-cloud.pem" ubuntu@<public-ip>
  ```
- **Lesson:** Read each error separately. "Not accessible" is a file problem, "could not resolve" is a typo, and "timed out" is usually the firewall.

## 7. Public IP changed after stop and start

- **Issue:** The website and SSH stopped working after the server was restarted.
- **Symptoms:** Timeouts on the old IP address.
- **Diagnosis:** The instance was Running with 2/2 checks passed, but the console showed a different Public IPv4 address.
- **Fix:** Used the new IP for SSH and the browser. The permanent fix is an Elastic IP or a domain name pointing to the server.
- **Lesson:** The private IP stays the same. The public IP changes unless it is fixed.

## 8. CPU spike caught by a CloudWatch alarm

- **Issue:** CPU usage spiked on the server.
- **Symptoms:** The alarm `project-cloud-cpu-high` moved from OK to In alarm, and an email alert arrived.
- **Diagnosis:** `htop` sorted by CPU% showed the `stress` process using almost all of the CPU.
- **Fix:** Stopped the process with `Ctrl+C`. The alarm returned to OK.
- **Setup:** Metric `CPUUtilization`, Average, 5-minute period, threshold greater than 70, notification through an SNS topic with a confirmed email subscription.

## 9. Disk running low: snapshot and EBS resize

- **Issue:** The disk was running out of space.
- **Symptoms:** `df -h` showed high usage on `/`.
- **Diagnosis:** `df -h` and `lsblk` showed the usage and the volume layout.
- **Fix:**
  1. Created an EBS snapshot first as a backup.
  2. Increased the volume size in the console.
  3. Grew the partition and filesystem inside Linux:
     ```
     sudo growpart /dev/nvme0n1 1
     sudo resize2fs /dev/nvme0n1p1
     df -h /
     ```
- **Lesson:** Growing a disk on AWS has two steps: the volume in AWS, then the partition and filesystem inside the server.

## 10. IAM console access blocked by an organization policy

- **Issue:** I could not enable console sign-in for a new IAM user.
- **Symptoms:**
  ```
  User: arn:aws:sts::<account-id>:assumed-role/<role-name>/<session>
  is not authorized to perform: iam:GetLoginProfile
  with an explicit deny in a service control policy
  ```
- **Diagnosis:** The error names the action, the role and the policy type. A service control policy (SCP) from AWS Organizations sits above the account, and an explicit deny overrides any allow inside the account.
- **Fix:** None inside the account. The next step would be to ask the organization administrator.
- **Lesson:** An explicit deny always wins.

## 11. "sudo is disabled on this machine"

- **Issue:** `sudo` failed while I was deploying my page.
- **Symptoms:** The message said `sudo` is disabled and pointed to Windows developer settings.
- **Diagnosis:** I had typed a Linux command in the Windows PowerShell window. The prompt showed `PS C:\...` instead of `ubuntu@...`.
- **Fix:** Ran the command in the SSH tab connected to the server.
- **Lesson:** Check the prompt before every command. Windows moves files in with `scp`, and the SSH tab does the server work.

---

# To add as I finish them

- Broken Nginx config (`sudo nginx -t`)
- Reading logs and HTTP status codes (403, 404, 502)
- Users and file permissions
