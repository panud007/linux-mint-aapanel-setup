# Step 5: aaPanel Installation

aaPanel is a free, open-source web hosting control panel that makes server management easy through a web interface.

## Download Installation Script

1. **Connect to VM via SSH** (from Windows):
```bash
ssh -p 2222 ngntd@localhost
```

2. **Download aaPanel installer**:
```bash
wget -O install.sh http://www.aapanel.com/script/install-ubuntu_6.0_en.sh
```

## Run Installation

1. **Execute installer**:
```bash
sudo bash install.sh
```

2. **Confirm installation**:
```
Do you want to install aaPanel to the /www directory now? (y/n):
```
Type: `y` and press Enter

3. **Wait for installation** (10-20 minutes)
   - Don't close the terminal
   - You'll see progress messages

## Save Login Credentials

When installation completes, you'll see:

```
==================================================================
Congratulations! Installed successfully!
==================================================================
aaPanel Internet Address: http://YOUR-IP:7800/a1b2c3d4
aaPanel Internal Address: http://YOUR-IP:7800/a1b2c3d4
username: abc123
password: xyz789
==================================================================
```

**IMPORTANT**: Copy and save:
- aaPanel URL (the `/a1b2c3d4` part is random)
- Username
- Password

## Access aaPanel Dashboard

1. **On Windows**, open browser

2. **Visit**:
```
http://localhost:7800/YOUR-RANDOM-PATH
```
Replace `YOUR-RANDOM-PATH` with the path from installation output

3. **Login** with username and password

4. **First Login Setup**:
   - Choose: **LNMP** (Linux + Nginx + MySQL + PHP)
   - Click **One-Click Install**
   - Select versions:
     - Nginx: `1.24` (Stable)
     - MySQL: `8.0` (if you need database)
     - PHP: `8.2` (if you need PHP)
   - Click **Submit**
   - Wait 5-10 minutes for installation

## Verify Installation

1. **In aaPanel**, click **Dashboard** (left menu)
2. You should see:
   - System information
   - CPU/RAM usage
   - Installed software list

## Change Default Password (Recommended)

1. Click **Panel** (left menu) → **Panel Settings**
2. Find **Panel Password**
3. Enter new password
4. Click **Save**

## Enable External Access (Optional)

By default, aaPanel only allows access from specific IPs.

1. **Panel** → **Security**
2. Find **Allowed Panel IP**
3. Add `0.0.0.0/0` to allow all IPs (for local VM, this is safe)
4. Click **Save**

## Common aaPanel Commands

**Check status:**
```bash
sudo systemctl status bt
```

**Restart aaPanel:**
```bash
sudo systemctl restart bt
```

**View panel URL again:**
```bash
sudo bt default
```

**Change panel password:**
```bash
sudo bt 5
```

---

**Next**: [Node.js Setup](06-nodejs-setup.md)
