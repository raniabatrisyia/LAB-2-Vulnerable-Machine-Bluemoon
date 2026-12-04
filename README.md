# Lab 2 – Vulnerable Machine: BlueMoon

| | |
|---|---|
| **Name** | RANIA BATRISYIA BINTI ABDUL RAHIM |
| **Student ID** | 52215125343 |
| **Class** | L01-B04 |
| **Course** | IKB21004 / IKB21403 Vulnerability Analysis |
| **Lab** | Lab 2 – Vulnerable Machine: BlueMoon |

## 1. Introduction

This report is for the Week 2 practical for IKB21403 – Vulnerability Analysis, using the BlueMoon 2021 vulnerable machine from VulnHub. The goal of this lab was to practice the full system hacking process on a machine that is meant to be attacked, in a controlled and isolated network.

Instead of just grabbing the flag, this report goes through each stage of the process: scanning the network, finding open ports, enumerating the web application, gaining initial access, moving to another user, and finally escalating to root through a Docker misconfiguration.

## 2. Lab Environment

- **Attacker Machine:** Kali Linux (VirtualBox)
- **Target Machine:** BlueMoon 2021 (VirtualBox)
- **Network Mode:** Host-Only / Internal network (shared local subnet)

## 3. Objective

Based on what was covered in the Week 2 lecture, system hacking generally follows these stages: reconnaissance, scanning, gaining access, privilege escalation, maintaining access, and clearing tracks. For this lab, the main focus was on the practical side — reconnaissance, scanning, gaining access, and privilege escalation up to root — and documenting the steps taken on the BlueMoon machine.

## 4. Steps Taken

### Step 1 – Finding the Target on the Network

Since the target machine gets an IP address automatically, the first thing to do was find out what that IP was. `ifconfig` was used to check the Kali machine's own network range, then `netdiscover` was run to send out ARP requests and catch any live hosts on the subnet.

![ifconfig and netdiscover command](screenshots/01-ifconfig-netdiscover.png)

The scan picked up 3 hosts on the network, and the target machine's IP was identified as `10.0.2.3`.

![netdiscover scan result](screenshots/02-netdiscover-result.png)

### Step 2 – Scanning Ports and Services (Nmap)

With the target IP known, an Nmap scan was run to check which ports were open and what services were running on them.

![nmap scan result](screenshots/03-nmap-scan.png)

The scan found 3 open ports:

| Port | Service | Version |
|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.3 |
| 22/tcp | SSH | OpenSSH 7.9p1 Debian |
| 80/tcp | HTTP | Apache httpd 2.4.38 |

### Step 3 – Checking the Web Application

Opening `http://10.0.2.3` in the browser showed a simple landing page with the message "The Game Begins". No links or buttons were visible on the page.

![webpage welcome page](screenshots/04-webpage-welcome.png)

### Step 4 – Looking for Hidden Directories (Gobuster)

Since the page had no visible links, Gobuster was used to brute-force for hidden directories using a medium wordlist.

![gobuster scan result](screenshots/05-gobuster-result.png)

Gobuster found a working path: `/hidden_text`, which returned a status code 200.

### Step 5 – Finding Login Info Through a QR Code

Going to `http://10.0.2.3/hidden_text` showed a "Maintenance" page with a "Thank You" link.

![maintenance page](screenshots/06-maintenance-page.png)

Following that link led to an image named `_QR_C0d3.png`, which was a QR code.

![QR code found on the page](screenshots/07-qr-code.png)

The QR code was scanned using an online QR decoder, and it revealed a shell script that contained FTP login details.

![QR code decoded to reveal credentials](screenshots/08-qr-decode-result.png)

From the decoded script, the FTP login details were:

- **FTP User:** userftp
- **FTP Password:** ftpp@ssword

### Step 6 – Logging Into FTP and Getting Files

Using the credentials found above, an FTP session was opened to the target to check what files were available.

![ftp login session](screenshots/09-ftp-session.png)

Two files were found and downloaded: `information.txt` and `p_lists.txt`.

`information.txt` gave a hint about a valid username on the system, `robin`, along with a note about a weak password:

![content of information.txt](screenshots/10-cat-information-txt.png)

`p_lists.txt` turned out to be a custom password wordlist, likely meant to be used against the `robin` account:

![content of p_lists.txt](screenshots/11-cat-plists-txt.png)

### Step 7 – Brute-Forcing SSH Login (Metasploit)

With a username (`robin`) and a small custom wordlist (`p_lists.txt`), Metasploit's `ssh_login` auxiliary module was used to try to brute-force the SSH login.

![msfconsole startup](screenshots/12-msfconsole-banner.png)

The `ssh_login` module was selected and the target IP was set as RHOSTS.

![searching and setting up the ssh_login module](screenshots/13-msf-search-setup.png)

The username `robin` and the password list `p_lists.txt` were then set as the module options.

![setting username and password list options](screenshots/14-msf-set-options.png)

Running the module returned a successful login, confirming a valid set of credentials.

![successful brute-force login](screenshots/15-msf-run-success.png)

**Valid credentials found:** `robin : k4rv3ndh4nh4ck3r`

### Step 8 – Getting a Shell on the Target

Using the credentials above, an SSH connection was made directly to the target machine, giving an interactive shell as the user `robin`.

![logging in through SSH](screenshots/16-ssh-login.png)

### Step 9 – Moving to Another User (jerry)

Once logged in as `robin`, `sudo -l` was run to check what commands this user was allowed to run with elevated permissions.

![checking sudo permissions](screenshots/17-sudo-l-check.png)

The result showed that `robin` could run a script, `/home/robin/project/feedback.sh`, as the user `jerry`, without needing a password. Looking at the script, it reads input for a "feedback" field and runs it directly as a command, which can be abused to get a shell.

![content of feedback.sh](screenshots/18-feedback-script.png)

By entering `/bin/bash` as the feedback input, the script executed it and gave a shell as the user `jerry`.

### Step 10 – Getting to Root (Docker Escape)

After getting a shell as `jerry`, checking the user's groups showed that `jerry` was part of the `docker` group. Since being in the docker group basically gives root-level access to the host, a container was started with the host's root filesystem mounted inside it, and `chroot` was used to switch into that filesystem — effectively becoming root on the actual machine.

![docker group abuse to get root access](screenshots/19-docker-root-escape.png)

## 5. Capturing the Flag

With root access, the root folder was checked and the flag file was read:

![reading the root flag](screenshots/20-root-flag.png)

**Flag:** `Fl4g{r00t-H4ckTh3Pl4n3t0nc34g61n}`

## 6. Summary

| Step | Action | Result |
|---|---|---|
| 1 | Network discovery | Found target IP 10.0.2.3 |
| 2 | Port scanning (Nmap) | FTP, SSH, HTTP open |
| 3–4 | Web enumeration (Gobuster) | Found hidden path /hidden_text |
| 5 | QR code decoding | Got FTP credentials |
| 6 | FTP access | Got username hint + password wordlist |
| 7 | SSH brute-force (Metasploit) | Valid login: robin |
| 8 | SSH login | Shell as robin |
| 9 | Sudo misconfiguration | Shell as jerry |
| 10 | Docker group abuse | Root access |

## 7. References

- IKB21403 Vulnerability Analysis – Week 2 lab material
- VulnHub – BlueMoon 2021 virtual machine
- Tools used: Nmap, Gobuster, Metasploit Framework, Docker
