# Step 4: SSH Setup

SSH allows you to control the Linux VM from Windows terminal without opening the VirtualBox window.

## Install OpenSSH Server

1. **Open Terminal** in Linux Mint

2. **Install SSH server**:
```bash
sudo apt install openssh-server -y
```

3. **Enable SSH to start on boot**:
```bash
sudo systemctl enable ssh
```

4. **Start SSH service**:
```bash
sudo systemctl start ssh
```

5. **Check SSH status**:
```bash
sudo systemctl status ssh
```

You should see:
```
● ssh.service - OpenBSD Secure Shell server
   Active: active (running)
```

Press `q` to exit.

## Find VM IP Address

```bash
ip addr show
```

Look for `inet` address under `enp0s3` or `eth0`:
```
inet 10.0.2.15/24
```

**Note**: With NAT networking, this is usually `10.0.2.15`

## Test SSH from Windows

1. **On Windows**, open **Command Prompt** or **PowerShell**

2. **Connect via SSH**:
```bash
ssh -p 2222 ngntd@localhost
```

**Explanation:**
- `-p 2222`: Use port 2222 (forwarded to VM's port 22)
- `ngntd`: Your username in Linux Mint
- `localhost`: Because we're connecting to local VM

3. **First connection**:
```
The authenticity of host '[localhost]:2222' can't be established.
Are you sure you want to continue connecting (yes/no)?
```
Type: `yes` and press Enter

4. **Enter password** when prompted

5. **Success!** You should see:
```
ngntd@ngntd-server:~$
```

## Useful SSH Commands

**Exit SSH session:**
```bash
exit
```

**Copy file from Windows to VM:**
```bash
scp -P 2222 file.txt ngntd@localhost:/home/ngntd/
```

**Copy file from VM to Windows:**
```bash
scp -P 2222 ngntd@localhost:/home/ngntd/file.txt C:\Users\YourName\Desktop\
```

## Troubleshooting

**Connection refused:**
- Check SSH is running: `sudo systemctl status ssh`
- Check port forwarding in VirtualBox settings

**Permission denied:**
- Verify username and password
- Check user exists: `whoami` in VM terminal

**Timeout:**
- Ensure VM is running
- Check firewall settings

---

**Next**: [aaPanel Installation](05-aapanel-install.md)
