# Step 2: Linux Mint Installation in VirtualBox

## Download Linux Mint ISO

1. Visit https://linuxmint.com/download.php
2. Choose **Linux Mint 21.3 "Virginia"**
3. Select **Cinnamon Edition** (64-bit)
4. Click a download mirror close to your location
5. Wait for download (~2.5GB)

## Create Virtual Machine

1. Open **VirtualBox**
2. Click **New** (blue icon)

### Basic Settings

- **Name**: `Linux-Mint-Server` (or any name you prefer)
- **Folder**: Keep default
- **Type**: `Linux`
- **Version**: `Ubuntu (64-bit)`
- Click **Next**

### Memory Size

- Set to **4096 MB** (4GB)
- Click **Next**

### Hard Disk

- Select **Create a virtual hard disk now**
- Click **Create**

### Hard Disk File Type

- Select **VDI (VirtualBox Disk Image)**
- Click **Next**

### Storage on Physical Hard Disk

- Select **Dynamically allocated**
- Click **Next**

### File Location and Size

- Keep default name
- Set size to **40.00 GB**
- Click **Create**

## Configure VM Before Installation

1. Select your VM → Click **Settings** (gear icon)

### System Settings

**Motherboard Tab:**
- Boot Order: Check `Hard Disk` and `Optical`, uncheck `Floppy`
- Keep other defaults

**Processor Tab:**
- Processors: Set to **4 CPUs**
- Enable **Enable PAE/NX**

### Storage Settings

1. Click **Controller: IDE** → **Empty**
2. Click the disk icon on the right → **Choose a disk file**
3. Select the Linux Mint ISO you downloaded
4. Click **OK**

### Network Settings

**Adapter 1 Tab:**
- Attached to: `NAT` (default)
- Click **Advanced** → **Port Forwarding**

**Add these port forwarding rules:**

Click **+** button for each rule:

| Name    | Protocol | Host IP   | Host Port | Guest IP | Guest Port |
|---------|----------|-----------|-----------|----------|------------|
| SSH     | TCP      | 127.0.0.1 | 2222      |          | 22         |
| HTTP    | TCP      | 127.0.0.1 | 8080      |          | 80         |
| HTTPS   | TCP      | 127.0.0.1 | 8443      |          | 443        |
| aaPanel | TCP      | 127.0.0.1 | 7800      |          | 7800       |
| NodeApp | TCP      | 127.0.0.1 | 3000      |          | 3000       |

- Click **OK** → **OK**

## Install Linux Mint

1. Select VM → Click **Start** (green arrow)
2. VM will boot from ISO

### Boot Menu

- Select **Start Linux Mint** (first option)
- Press **Enter**
- Wait for live desktop to load (1-2 minutes)

### Start Installation

1. Double-click **Install Linux Mint** icon on desktop
2. **Language**: Select `English` → **Continue**
3. **Keyboard layout**: Choose your layout → **Continue**
4. **Multimedia codecs**: Check `Install multimedia codecs` → **Continue**
5. **Installation type**: 
   - Select `Erase disk and install Linux Mint`
   - Click **Install Now**
   - Click **Continue** on warning dialog

### Location and User Setup

1. **Timezone**: Select your timezone → **Continue**

2. **User Information**:
   - Your name: `NGNTD Admin` (or your name)
   - Computer name: `ngntd-server`
   - Username: `ngntd`
   - Password: (choose a strong password)
   - Confirm password: (repeat password)
   - Select: **Log in automatically** (for easier VM access)
   - Click **Continue**

### Wait for Installation

- Installation takes 10-20 minutes
- You can see progress in the slideshow

### Complete Installation

1. When prompted: **Restart Now**
2. Press **Enter** when asked to remove installation medium
3. VM will restart

## First Boot

1. Wait for desktop to load
2. **Welcome Screen** appears:
   - You can explore or click **Close**
3. **Update Manager** may appear:
   - Click **OK** to install updates (recommended)
   - Or click **Close** to do it later

## Remove Installation ISO

1. In VirtualBox window: **Devices** → **Optical Drives** → **Remove disk from virtual drive**
2. This prevents booting from ISO on next restart

---

**Next**: [Initial Configuration](03-initial-config.md)
