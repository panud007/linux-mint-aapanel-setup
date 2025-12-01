# Step 7: Deploying Node.js Applications

Deploy a Next.js or any Node.js application using aaPanel.

## Method 1: Deploy from GitHub (Recommended)

### Add Node Project in aaPanel

1. **In aaPanel**, click **Website** → **Node Project**

2. **Click** `Add Node Project`

3. **Configure Project**:
   - **Run User**: `www`
   - **Project Path**: Click folder icon
     - Click **Remote Download**
     - **URL**: `https://github.com/username/repository.git`
     - Click **OK**
     - Wait for clone to complete
     - Select the cloned folder
     - Click **Select**
   - **Run Command**: `npm run start`
   - **Port**: `3000` (or your app's port)
   - **Node Version**: `v20`
   - Click **Submit**

### Install Dependencies and Build

1. **Click** on project name → **Terminal** tab

2. **Install packages**:
```bash
npm install
```

3. **Build application** (for Next.js):
```bash
npm run build
```

4. **Restart project**:
   - Click **Restart** button

### Access Application

Open browser:
```
http://localhost:3000
```

## Method 2: Manual Upload

### Upload Files

1. **In aaPanel**, click **Files** (left menu)

2. **Navigate** to `/www/wwwroot/`

3. **Create folder**: `my-app`

4. **Upload** your project files (or use SFTP)

### Configure Node Project

1. **Website** → **Node Project** → **Add Node Project**

2. **Settings**:
   - **Project Path**: `/www/wwwroot/my-app`
   - **Run Command**: `npm run start`
   - **Port**: `3000`
   - **Node Version**: `v20`

3. **In Terminal**:
```bash
cd /www/wwwroot/my-app
npm install
npm run build  # if needed
```

4. **Restart project**

## Setup Reverse Proxy (Optional)

To access app via port 80 instead of 3000:

1. **Website** → **Add Site**
   - **Domain**: `localhost` or your domain
   - Click **Submit**

2. **Click domain** → **Reverse Proxy**
   - **Target URL**: `http://127.0.0.1:3000`
   - Click **Save**

3. **Access via**:
```
http://localhost:8080
```

## Update Application

### From GitHub

```bash
cd /www/wwwroot/your-app
git pull origin main
npm install
npm run build
# Restart in aaPanel
```

### Manual

1. Upload new files via aaPanel Files
2. Restart project

## Troubleshooting

**App won't start:**
- Check logs in aaPanel Terminal tab
- Verify `package.json` has correct start script
- Check port is not in use

**Can't access app:**
- Verify port forwarding in VirtualBox
- Check firewall: `sudo ufw status`
- Ensure app is running in aaPanel

**Build fails:**
- Check Node.js version matches project requirements
- Verify all dependencies in `package.json`
- Check disk space: `df -h`

---

**Congratulations!** Your server is ready to deploy applications! 🎉

For specific project examples, see:
- [NGNTD Store Deployment](https://github.com/panud007/ngntd-store)
