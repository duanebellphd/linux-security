# Basic Security Best Practices for Linux Systems

This document outlines basic security best practices for securing a Linux-based system (e.g., Ubuntu, CentOS) by implementing **limited user account access**, **hardened SSH**, and **Fail2Ban for SSH login protection**. These measures help reduce the attack surface and protect against unauthorized access.

---

## 1. Limited User Account Access
Restricting user account access minimizes the risk of unauthorized access and limits the damage potential of compromised accounts.

- **Avoid Using the Root Account for Routine Tasks**:
  - Disable direct root login (covered in SSH hardening below) and create non-root users with `sudo` privileges for administrative tasks.
  - **How**: Create a user with `sudo` access:
    ```bash
    sudo adduser username
    sudo usermod -aG sudo username
    ```
- **Limit User Privileges**:
  - Assign minimal permissions to users based on their roles (principle of least privilege).
  - **How**: Use `sudo` for specific commands instead of full root access, or edit `/etc/sudoers` (via `visudo`) to restrict commands:
    ```bash
    sudo visudo
    # Example: Allow user to run only specific commands
    username ALL=(ALL) NOPASSWD: /usr/bin/apt update, /usr/bin/apt upgrade
    ```
- **Lock Unused Accounts**:
  - Disable or lock accounts that are not in use to prevent exploitation.
  - **How**: Lock an account:
    ```bash
    sudo passwd -l username
    ```
    Or disable shell access:
    ```bash
    sudo usermod -s /bin/false username
    ```
- **Use Strong Password Policies**:
  - Enforce strong passwords with a mix of characters, numbers, and symbols, and require regular updates.
  - **How**: Install and configure `libpam-pwquality` (on Debian/Ubuntu) to enforce password policies:
    ```bash
    sudo apt install libpam-pwquality
    sudo nano /etc/security/pwquality.conf
    # Example settings
    minlen = 12
    dcredit = -1  # Require at least 1 digit
    ucredit = -1  # Require at least 1 uppercase
    lcredit = -1  # Require at least 1 lowercase
    ocredit = -1  # Require at least 1 special character
    ```

---

## 2. Hardened SSH
Hardening SSH secures remote access by reducing vulnerabilities and preventing common attacks like brute-force attempts.

- **Change the Default SSH Port**:
  - Move SSH from the default port (22) to a non-standard port (e.g., 2222) to avoid automated scans.
  - **How**: Edit `/etc/ssh/sshd_config`:
    ```bash
    sudo nano /etc/ssh/sshd_config
    # Change or add:
    Port 2222
    ```
    Restart SSH:
    ```bash
    sudo systemctl restart sshd
    ```
- **Disable Root Login**:
  - Prevent direct root access to reduce the risk of brute-force attacks on the root account.
  - **How**: In `/etc/ssh/sshd_config`:
    ```bash
    PermitRootLogin no
    ```
    Restart SSH:
    ```bash
    sudo systemctl restart sshd
    ```
- **Use SSH Key Authentication and Disable Password Authentication**:
  - Replace passwords with SSH keys for stronger authentication and disable password logins.
  - **How**:
    1. Generate a key pair on the client:
       ```bash
       ssh-keygen -t rsa -b 4096
       ```
    2. Copy the public key to the server:
       ```bash
       ssh-copy-id user@server-ip
       ```
    3. Disable password authentication in `/etc/ssh/sshd_config`:
       ```bash
       PasswordAuthentication no
       ```
    4. Restart SSH:
       ```bash
       sudo systemctl restart sshd
       ```
- **Limit SSH Access to Specific Users**:
  - Restrict SSH access to authorized users only.
  - **How**: In `/etc/ssh/sshd_config`:
    ```bash
    AllowUsers user1 user2
    ```
    Restart SSH:
    ```bash
    sudo systemctl restart sshd
    ```
- **Implement Idle Timeout**:
  - Disconnect idle sessions to prevent unauthorized use of unattended connections.
  - **How**: In `/etc/ssh/sshd_config`:
    ```bash
    ClientAliveInterval 300
    ClientAliveCountMax 2
    ```
    Restart SSH:
    ```bash
    sudo systemctl restart sshd
    ```
- **Restrict SSH Access with a Firewall**:
  - Limit SSH access to specific IP addresses or ranges.
  - **How**: Using `ufw` (Uncomplicated Firewall):
    ```bash
    sudo ufw allow from <trusted-ip> to any port 22
    sudo ufw deny 22
    ```

---

## 3. Fail2Ban for SSH Login Protection
Fail2Ban is a tool that monitors log files for suspicious activity (e.g., repeated failed login attempts) and bans offending IP addresses to protect against brute-force attacks.

- **Install Fail2Ban**:
  - Install the Fail2Ban package on your system.
  - **How**: On Debian/Ubuntu:
    ```bash
    sudo apt update
    sudo apt install fail2ban
    ```
    On CentOS/RHEL:
    ```bash
    sudo yum install fail2ban
    ```
- **Configure Fail2Ban for SSH**:
  - Enable and customize the SSH jail to monitor SSH logs and ban malicious IPs.
  - **How**:
    1. Copy the default configuration to a local file to avoid overwriting during updates:
       ```bash
       sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
       ```
    2. Edit the configuration:
       ```bash
       sudo nano /etc/fail2ban/jail.local
       ```
       Ensure the `[sshd]` jail is enabled and configured. Example settings:
       ```ini
       [sshd]
       enabled = true
       port = 22  # Or your custom SSH port
       filter = sshd
       logpath = /var/log/auth.log  # On CentOS/RHEL, use /var/log/secure
       maxretry = 5  # Number of failed attempts before banning
       findtime = 600  # Time window (in seconds) for counting retries
       bantime = 3600  # Ban duration (in seconds, 1 hour here)
       ```
    3. Restart Fail2Ban to apply changes:
       ```bash
       sudo systemctl restart fail2ban
       ```
- **Verify Fail2Ban Operation**:
  - Check that Fail2Ban is running and actively monitoring SSH logs.
  - **How**: Check status:
    ```bash
    sudo systemctl status fail2ban
    ```
    View banned IPs for the SSH jail:
    ```bash
    sudo fail2ban-client status sshd
    ```
- **Customize Ban Policies (Optional)**:
  - Adjust `maxretry`, `findtime`, and `bantime` based on your security needs. For stricter protection, reduce `maxretry` or increase `bantime`.
  - Optionally, set up email notifications for ban actions by configuring the `action` parameter in the jail settings (requires a mail server setup).

---

## General Notes and Tips
- **Backup Configurations**: Always back up configuration files (e.g., `/etc/ssh/sshd_config`, `/etc/fail2ban/jail.local`) before making changes to avoid accidental lockouts or errors.
  ```bash
  sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
---

## 4. Additional Security Considerations
Beyond the core practices of limited user account access, hardened SSH, and Fail2Ban, consider the following measures to further secure your Linux system. These address system-wide security, network protection, and proactive monitoring.

### 4.1. System Hardening
- **Disable Unused Services**:
  - Reduce the attack surface by disabling unnecessary services or daemons that are not required for your system's operation.
  - **How**: List active services and disable those not needed:
    ```bash
    sudo systemctl list-unit-files --state=enabled
    sudo systemctl disable <service-name>
    sudo systemctl stop <service-name>
    ```
    Example: Disable `avahi-daemon` if not using local network discovery:
    ```bash
    sudo systemctl disable avahi-daemon
    sudo systemctl stop avahi-daemon
    ```
- **Secure File Permissions**:
  - Ensure critical system files and directories have restrictive permissions to prevent unauthorized access or modification.
  - **How**: Check and set permissions for key files:
    ```bash
    sudo chmod 600 /etc/shadow  # Restrict password file access
    sudo chmod 644 /etc/passwd  # Publicly readable but not writable
    sudo find /etc -type f -exec chmod o-w {} \;  # Remove write access for others in /etc
    ```
- **Enable Secure Boot (if applicable)**:
  - Use Secure Boot to ensure only trusted software is loaded during the boot process, protecting against rootkits and boot-sector malware.
  - **How**: Enable Secure Boot in your system's BIOS/UEFI settings and configure it to use signed kernels and bootloaders. Check your distribution's documentation for specific steps.
- **Install a Security Module (e.g., SELinux or AppArmor)**:
  - Use mandatory access control (MAC) systems like SELinux (CentOS/RHEL) or AppArmor (Ubuntu) to enforce security policies and restrict processes.
  - **How**: For AppArmor on Ubuntu (often pre-installed):
    ```bash
    sudo apt install apparmor-profiles
    sudo aa-status  # Check active profiles
    ```
    For SELinux on CentOS/RHEL:
    ```bash
    sudo setenforce 1  # Enable enforcing mode
    sudo nano /etc/selinux/config
    # Set SELINUX=enforcing
    ```
    Learn basic policy management to avoid breaking applications.

### 4.2. Network Security
- **Set Up a Firewall**:
  - Beyond SSH restrictions, configure a firewall to block unauthorized inbound and outbound traffic.
  - **How**: Use `ufw` (Uncomplicated Firewall) or `iptables`:
    ```bash
    sudo ufw default deny incoming  # Deny all incoming by default
    sudo ufw default allow outgoing  # Allow outgoing traffic
    sudo ufw allow <port>/<protocol>  # Allow specific services (e.g., 80/tcp for HTTP)
    sudo ufw enable
    ```
    Example: Allow HTTP and HTTPS:
    ```bash
    sudo ufw allow 80/tcp
    sudo ufw allow 443/tcp
    ```
- **Disable IPv6 (if not needed)**:
  - If your system does not require IPv6, disable it to reduce potential attack vectors.
  - **How**: Edit `/etc/sysctl.conf`:
    ```bash
    sudo nano /etc/sysctl.conf
    # Add the following lines:
    net.ipv6.conf.all.disable_ipv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.lo.disable_ipv6 = 1
    ```
    Apply changes:
    ```bash
    sudo sysctl -p
    ```
- **Use a VPN for Remote Access**:
  - Add an extra layer of security by requiring SSH or other remote access only through a VPN (e.g., WireGuard or OpenVPN).
  - **How**: Install and configure WireGuard:
    ```bash
    sudo apt install wireguard
    # Follow setup guides for server and client configuration
    ```
    Restrict SSH to VPN IP ranges via firewall rules.
- **Monitor Network Traffic**:
  - Use tools like `netstat`, `ss`, or `iftop` to monitor active connections and detect suspicious network activity.
  - **How**: Install and use `iftop` for real-time monitoring:
    ```bash
    sudo apt install iftop
    sudo iftop
    ```

### 4.3. Software and Patch Management
- **Enable Automatic Updates (for Critical Patches)**:
  - Ensure your system stays protected against known vulnerabilities by automating security updates.
  - **How**: On Ubuntu, configure `unattended-upgrades`:
    ```bash
    sudo apt install unattended-upgrades
    sudo dpkg-reconfigure --priority=low unattended-upgrades
    # Enable automatic security updates
    ```
    On CentOS/RHEL, use `yum-cron`:
    ```bash
    sudo yum install yum-cron
    sudo systemctl enable yum-cron
    sudo systemctl start yum-cron
    ```
- **Remove Unnecessary Software**:
  - Uninstall unused or unnecessary packages to minimize potential vulnerabilities.
  - **How**: List installed packages and remove unneeded ones:
    ```bash
    dpkg --list  # On Debian/Ubuntu
    sudo apt remove <package-name>
    rpm -qa  # On CentOS/RHEL
    sudo yum remove <package-name>
    ```

### 4.4. Monitoring and Logging
- **Set Up Centralized Logging**:
  - Use a centralized logging system (e.g., rsyslog or a SIEM solution) to aggregate logs for easier monitoring and analysis.
  - **How**: Configure `rsyslog` to forward logs to a remote server:
    ```bash
    sudo nano /etc/rsyslog.conf
    # Add:
    *.* @<remote-log-server-ip>:514  # UDP
    # Or *.* @@<remote-log-server-ip>:514  # TCP
    sudo systemctl restart rsyslog
    ```
- **Install an Intrusion Detection System (IDS)**:
  - Use tools like AIDE (Advanced Intrusion Detection Environment) to monitor file integrity and detect unauthorized changes.
  - **How**: Install and initialize AIDE:
    ```bash
    sudo apt install aide
    sudo aideinit  # Initialize database
    sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
    # Run periodic checks via cron
    sudo crontab -e
    # Add: 0 5 * * * /usr/bin/aide --check
    ```
- **Monitor User Activity**:
  - Track user commands and logins to detect suspicious behavior using tools like `auditd`.
  - **How**: Install and configure `auditd`:
    ```bash
    sudo apt install auditd
    sudo systemctl enable auditd
    sudo nano /etc/audit/audit.rules
    # Add rules, e.g., monitor sudo commands:
    -a exit,always -F arch=b64 -S execve -k sudo-log
    ```
    Restart `auditd`:
    ```bash
    sudo systemctl restart auditd
    ```

### 4.5. Backup and Recovery
- **Regular Backups**:
  - Maintain regular backups of critical data and system configurations to recover from ransomware or system failures.
  - **How**: Use tools like `rsync` for backups:
    ```bash
    sudo rsync -avz /etc /path/to/backup/
    ```
    Automate with cron:
    ```bash
    sudo crontab -e
    # Add: 0 2 * * * rsync -avz /etc /path/to/backup/
    ```
    Store backups offline or on a secure, separate system.
- **Test Recovery Procedures**:
  - Periodically test your backup and recovery process to ensure data can be restored.
  - **How**: Simulate a restore operation in a test environment to validate backups.

### 4.6. User Awareness and Policies
- **Educate Users**:
  - Train users on security best practices, such as avoiding phishing emails, using strong passwords, and reporting suspicious activity.
  - **How**: Provide documentation or conduct training sessions if managing multiple users.
- **Enforce Security Policies**:
  - Define and enforce policies for password changes, software installation, and access control.
  - **How**: Document policies in a shared location (e.g., internal wiki) and use tools like `pam_tally2` to enforce login attempt limits.

### 4.7. Container and Application Security (if applicable)
- **Secure Containers (e.g., Docker)**:
  - If using containers, limit their privileges, use read-only filesystems, and regularly update images.
  - **How**: Run Docker containers with restricted capabilities:
    ```bash
    docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE -d <image>
    ```
    Scan images for vulnerabilities:
    ```bash
    docker scan <image-name>
    ```
- **Secure Web Applications**:
  - If hosting web services, use TLS/SSL, enforce strong authentication, and apply security headers.
  - **How**: Use Let’s Encrypt for free SSL certificates:
    ```bash
    sudo apt install certbot
    sudo certbot --apache  # Or --nginx, depending on your server
    ```

### 4.8. Compliance and Auditing
- **Adhere to Security Standards**:
  - Align with industry standards like PCI DSS, HIPAA, or NIST if applicable to your environment.
  - **How**: Use tools like OpenSCAP to audit and enforce compliance:
    ```bash
    sudo apt install scap-security-guide
    sudo oscap xccdf eval --profile standard /usr/share/xml/scap/ssg/content/ssg-ubuntu2004-ds.xml
    ```
- **Conduct Regular Security Audits**:
  - Perform periodic vulnerability scans and penetration testing to identify weaknesses.
  - **How**: Use tools like `nmap` or `OpenVAS` for scanning:
    ```bash
    sudo apt install nmap
    sudo nmap -sV <target-ip>  # Scan for open ports and services
    ```

---

## 5. Final Thoughts
Security is an ongoing process, not a one-time task. Regularly review logs, update configurations, and stay informed about new vulnerabilities and patches. Consider subscribing to security mailing lists (e.g., your distribution's security announcements) or using vulnerability alert services. Tailor these practices to your specific environment, balancing security with usability.

If managing multiple systems, use configuration management tools like Ansible, Puppet, or Chef to enforce consistent security policies across your infrastructure.
