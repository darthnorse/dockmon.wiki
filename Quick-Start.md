# Quick Start

Get DockMon running in under 5 minutes!

## Choose Your Platform

DockMon runs on any system with Docker. Pick your installation method:

- **🐧 Linux** (Ubuntu, Debian, RHEL, Fedora, etc.) - [Docker Compose Installation](#docker-compose-installation) ✅
- **🖥️ unRAID** - [Installation Guide](Installation#unraid) ✅ Tested
- **📦 Synology NAS** - [Installation Guide](Installation#synology-nas) ⚠️ Untested
- **📦 QNAP NAS** - [Installation Guide](Installation#qnap-nas) ⚠️ Untested
- **🔧 Other platforms** - [Full Installation Guide](Installation)

---

## Docker Compose Installation

**For Linux systems and standard Docker setups:**

### 1. Clone the Repository

```bash
git clone https://github.com/darthnorse/dockmon.git
cd dockmon
```

### 2. Start DockMon

```bash
docker compose up -d
```

That's it! DockMon will:
- Build and start the container
- Generate a self-signed SSL certificate
- Initialize the database
- **Automatically configure local Docker monitoring** (no manual setup needed!)

### 3. Access DockMon

Open your browser and navigate to:

```
https://localhost:8001
```

⚠️ **You'll see a security warning** because DockMon uses a self-signed certificate. This is normal and expected.

**To proceed:**
- Chrome/Edge: Click "Advanced" → "Proceed to localhost (unsafe)"
- Firefox: Click "Advanced" → "Accept the Risk and Continue"
- Safari: Click "Show Details" → "visit this website"

### 4. First Login

**Default Credentials:**
- Username: `admin`
- Password: `dockmon123`

⚠️ **IMPORTANT:** You'll be required to change the password immediately on first login. Use a strong password!

## What's Next?

### Automatic Local Docker Setup ✅

DockMon automatically adds your local Docker instance on first startup. You should immediately see:
- Your local Docker host listed
- All running containers
- Real-time status updates

### Configure Remote Hosts (Optional)

Want to monitor Docker on other servers? See:
- [Managing Hosts](Managing-Hosts) - Add remote Docker hosts
- [Remote Docker Setup](Remote-Docker-Setup) - Configure secure remote connections

### Set Up Alerts (Optional)

Get notified when containers go down:
1. [Configure Notification Channels](Notifications) - Discord, Slack, Telegram, Pushover
2. [Create Alert Rules](Alert-Rules) - Define which containers to monitor

### Explore the Dashboard

- **Container Cards** - See all containers across all hosts
- **Start/Stop/Restart** - Manage containers with one click
- **Auto-Restart Toggle** - Enable automatic restart for critical containers
- **Real-Time Updates** - No refresh needed, updates happen automatically

## Verifying Installation

Check that everything is working:

```bash
# Check container status
docker ps | grep dockmon

# View logs
docker logs dockmon

# Check health
curl -k https://localhost:8001
```

You should see:
- Container status: `healthy`
- Logs showing successful startup
- DockMon login page when accessing the URL

## Troubleshooting

### Container shows as "unhealthy"

Wait 30-60 seconds for the health check to pass. If it remains unhealthy:

```bash
# Check logs for errors
docker logs dockmon --tail 50

# Restart the container
docker compose restart
```

### Can't access https://localhost:8001

1. Verify the container is running: `docker ps`
2. Check if port 8001 is in use: `lsof -i :8001`
3. Try accessing via IP: `https://127.0.0.1:8001`

### "Connection refused" error

The backend might still be starting. Wait 30 seconds and try again.

### More Issues?

See the [Troubleshooting](Troubleshooting) page for detailed solutions.

## Next Steps

- [First Time Setup](First-Time-Setup) - Complete initial configuration
- [Dashboard Overview](Dashboard) - Learn about the dashboard features
- [Managing Hosts](Managing-Hosts) - Add remote Docker hosts
- [Configuration](Configuration) - Configure alerts and notifications