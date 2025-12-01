# Step 6: Node.js Setup in aaPanel

Install Node.js to run JavaScript applications on the server.

## Install Node Version Manager

1. **In aaPanel Dashboard**, click **App Store** (left menu)

2. **Search** for: `Node Version Manager`

3. **Click Install** next to "Node Version Manager"

4. **Wait** for installation (1-2 minutes)

5. **Click Settings** (gear icon) on Node Version Manager

## Install Node.js Version

1. **In Node Version Manager settings**:
   - Find **v20.x.x** (LTS version)
   - Click **Install** next to it
   - Wait 3-5 minutes

2. **Verify installation**:
   - Close settings window
   - In SSH terminal, run:
   ```bash
   node --version
   ```
   Should show: `v20.x.x`

   ```bash
   npm --version
   ```
   Should show: `10.x.x`

## Install PM2 (Process Manager)

PM2 keeps Node.js apps running in background.

```bash
sudo npm install -g pm2
```

Verify:
```bash
pm2 --version
```

## Test Node.js

Create a test file:

```bash
echo 'console.log("Node.js is working!")' > test.js
node test.js
```

Should output: `Node.js is working!`

Clean up:
```bash
rm test.js
```

---

**Next**: [Deploying Applications](07-deploy-apps.md)
