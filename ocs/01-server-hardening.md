 Module 1: Server Provisioning & Security Hardening

## 1. Hypervisor Integration (QEMU Guest Agent)
Installed the **QEMU (Quick Emulator) Guest Agent** so Proxmox can monitor the VM's (Virtual Machine's) IP (Internet Protocol) address and perform clean shutdowns and filesystem freezes during snapshots.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install qemu-guest-agent -y
sudo shutdown -h now
```
*Enabled **Use QEMU Guest Agent** in Proxmox VM Options and created baseline snapshot `01-clean-base`.*

---

## 2. Least-Privilege Administrator Account
Disabled reliance on the unrestricted `root` account by creating a dedicated `sysadmin` user with audited `sudo` (Superuser Do) privileges.

```bash
sudo adduser sysadmin
sudo usermod -aG sudo sysadmin
groups sysadmin
```

---

## 3. Passwordless SSH (Secure Shell) Authentication
Generated an **Ed25519** cryptographic key pair on the client workstation, deployed the public key to `~/.ssh/authorized_keys` with strict permissions
(`700` on `~/.ssh`, `600` on `authorized_keys`), and configured a local `~/.ssh/config` host alias (`ssh lab`).

### Hardening `/etc/ssh/sshd_config`
Backed up `/etc/ssh/sshd_config` to `/etc/ssh/sshd_config.bak` and enforced key-only authentication:
```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Validated syntax before restarting the daemon:
```bash
sudo sshd -t
sudo systemctl restart ssh
```

---

## 4. Firewall Configuration (UFW)
Configured **UFW (Uncomplicated Firewall)** with a default-deny incoming policy while permitting OpenSSH (`22/tcp`).

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```
*Created post-hardening Proxmox snapshot `02-hardened-server`.*
