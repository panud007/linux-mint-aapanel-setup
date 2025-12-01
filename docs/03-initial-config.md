# Step 3: Initial Configuration

## Update System

1. **Open Terminal**: Press `Ctrl + Alt + T`

2. **Update package lists**:
```bash
sudo apt update
```
- Enter your password when prompted
- Wait for package list to update

3. **Upgrade installed packages**:
```bash
sudo apt upgrade -y
```
- This may take 5-10 minutes
- Press `Y` if asked to confirm

4. **Reboot system**:
```bash
sudo reboot
```

## Install Essential Tools

After reboot, open Terminal again:

```bash
sudo apt install -y curl wget git vim net-tools
```

**What these do:**
- `curl` & `wget`: Download files from internet
- `git`: Version control (for cloning repositories)
- `vim`: Text editor
- `net-tools`: Network utilities (ifconfig, etc.)

## Check System Information

```bash
# Check Linux version
lsb_release -a

# Check available memory
free -h

# Check disk space
df -h

# Check CPU info
lscpu
```

## Set Static Hostname (Optional)

```bash
sudo hostnamectl set-hostname ngntd-server
```

Verify:
```bash
hostname
```

---

**Next**: [SSH Setup](04-ssh-setup.md)
