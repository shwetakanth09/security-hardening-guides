# Linux Server Hardening Guide

## 1. SSH Hardening

Edit `/etc/ssh/sshd_config`:

```
Port 2222                          # Change from default 22
PermitRootLogin no                 # Disable root login
PasswordAuthentication no           # Use key-based auth only
PubkeyAuthentication yes
MaxAuthTries 3                     # Limit auth attempts
ClientAliveInterval 300            # Drop idle connections after 5min
ClientAliveCountMax 2
AllowUsers deploy admin            # Whitelist specific users
```

Restart: `sudo systemctl restart sshd`

## 2. Firewall (UFW)

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow 2222/tcp                 # SSH (new port)
ufw allow 80/tcp                   # HTTP
ufw allow 443/tcp                  # HTTPS
ufw --force enable
```

## 3. Automatic Security Updates

```bash
apt install unattended-upgrades
dpkg-reconfigure --priority=low unattended-upgrades
```

## 4. Fail2Ban

```bash
apt install fail2ban
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
systemctl enable fail2ban
```

## 5. Audit System

```bash
apt install auditd
auditctl -e 1                      # Enable auditing
auditctl -a exit,always -S execve  # Monitor command execution
```

## 6. File Integrity

```bash
apt install aide
aideinit                             # Initialize database
mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
aide --check                         # Check integrity
```

## 7. Kernel Hardening

Add to `/etc/sysctl.conf`:

```
net.ipv4.tcp_syncookies = 1
net.ipv4.ip_forward = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_source_route = 0
kernel.randomize_va_space = 2
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
```

Apply: `sudo sysctl -p`
