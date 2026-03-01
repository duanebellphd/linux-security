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
