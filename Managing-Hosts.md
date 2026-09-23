# Managing Hosts

Learn how to add, configure, and manage Docker hosts in DockMon.

## Overview

DockMon can monitor containers across **unlimited Docker hosts**, both local and remote. Each host appears in the dashboard with its own containers, allowing you to manage your entire Docker infrastructure from one place.

---

## Host Types

### Local Docker Host

**What it is:** The Docker instance running on the same machine as DockMon.

**Connection:** Unix socket (`unix:///var/run/docker.sock`)

**Setup:** **Automatic** - DockMon configures this on first run, no manual setup needed!

**Security:** Secure - socket access is local only

### Remote Docker Host (Agent) - Recommended

**What it is:** Docker running on another server, monitored via the DockMon Agent.

**Connection:** WebSocket (`agent://[agent-id]`)

**Setup:** Install the DockMon Agent on the remote host and register it with a token.

**Security:** Secure - Agent initiates outbound connection, no ports to expose on remote host.

**Why use Agent:**
- No firewall/port configuration needed on remote host
- Works through NAT and firewalls (agent connects outbound)
- Simpler setup - no certificate management
- Network-resilient updates (agent completes operations independently)
- Supports container updates, health checks, and compose deployments

### Remote Docker Host (mTLS) - Legacy

**What it is:** Docker running on another server, accessed directly via Docker API.

**Connection:** TCP with mTLS (`tcp://[ip]:2376`)

**Setup:** Manual certificate generation and Docker daemon configuration required - see [Remote Docker Setup](Remote-Docker-Setup)

**Security:** Requires mTLS certificates - never use insecure TCP in production!

**When to use mTLS instead of Agent:**
- You cannot install software on the remote host
- Corporate policy requires direct Docker API access
- You have existing mTLS infrastructure

---

## Adding a Host

### Method 1: Install DockMon Agent (Recommended for Remote Hosts)

The DockMon Agent is the easiest and most reliable way to monitor remote Docker hosts.

#### Step 1: Generate Registration Token

1. Navigate to **Hosts** in the sidebar
2. Click **"Add Host"** button
3. Select **"Agent"** tab
4. Click **"Generate Token"**
5. Copy the installation command shown

#### Step 2: Install Agent on Remote Host

**Option A: Docker (Recommended)**

Run the command from Step 1 on your remote host:

```bash
docker run -d \
  --name dockmon-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -e DOCKMON_URL=https://your-dockmon-server.com \
  -e DOCKMON_TOKEN=your-registration-token \
  ghcr.io/darthnorse/dockmon-agent:0.7.0
```

**Option B: Systemd Service (Bare Metal)**

For hosts without Docker or where you prefer a system service:

```bash
# Download binary (amd64)
curl -L https://github.com/darthnorse/dockmon/releases/download/agent-v0.7.0/dockmon-agent-linux-amd64 \
  -o /usr/local/bin/dockmon-agent
chmod +x /usr/local/bin/dockmon-agent

# Create systemd service
cat > /etc/systemd/system/dockmon-agent.service << 'EOF'
[Unit]
Description=DockMon Agent
After=network.target docker.service

[Service]
Type=simple
Environment=DOCKMON_URL=https://your-dockmon-server.com
Environment=DOCKMON_TOKEN=your-registration-token
ExecStart=/usr/local/bin/dockmon-agent
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Start service
systemctl daemon-reload
systemctl enable --now dockmon-agent
```

#### Step 3: Verify Connection

Once the agent connects:
- The host automatically appears in DockMon
- Status shows "Online" with agent indicator
- Containers are immediately visible

### Method 2: Add mTLS Host (Legacy)

For situations where you cannot use the Agent:

1. Navigate to **Hosts** in the sidebar
2. Click **"Add Host"** button
3. Select **"Manual"** tab
4. Fill in the host details:
   - **Name:** Descriptive name
   - **URL:** `tcp://[ip]:2376`
   - **CA Certificate:** Paste CA cert content
   - **Client Certificate:** Paste client cert content
   - **Client Key:** Paste client key content
5. Click **"Test Connection"**
6. If successful, click **"Save"**

See [Remote Docker Setup (mTLS)](Remote-Docker-Setup) for certificate generation.

### Method 3: During First Run

**Local Docker** is automatically added when you first start DockMon. No action needed!

---

## Host Configuration Fields

### Name
**Required:** Yes
**Example:** `Production Server`, `NAS Docker`, `Dev Machine`

**Description:** A friendly name to identify this host in the dashboard.

**Best practices:**
- Use descriptive names (not "Docker 1", "Docker 2")
- Include environment (Production, Staging, Dev)
- Include location if managing multiple sites

### URL (mTLS hosts only)
**Required:** Yes (for mTLS hosts)
**Format:**
- Local: `unix:///var/run/docker.sock`
- Remote (secure): `tcp://192.168.1.100:2376`
- Remote (insecure): `tcp://192.168.1.100:2375` (NOT recommended)

**Important:**
- Port **2376** = TLS (secure)
- Port **2375** = No TLS (insecure)
- Always use port 2376 for remote hosts in production

### TLS Certificates (For mTLS Hosts Only)

When connecting to remote Docker hosts via mTLS, you need three certificates:

#### CA Certificate
**What it is:** Certificate Authority that signed the server and client certificates
**Format:** PEM format, starts with `-----BEGIN CERTIFICATE-----`

#### Client Certificate
**What it is:** Certificate that identifies DockMon to the remote Docker daemon
**Format:** PEM format, starts with `-----BEGIN CERTIFICATE-----`

#### Client Key
**What it is:** Private key for the client certificate
**Format:** PEM format, starts with `-----BEGIN RSA PRIVATE KEY-----` or `-----BEGIN PRIVATE KEY-----`
**Important:** Keep this secret! Never commit to git or share publicly.

See [Remote Docker Setup (mTLS)](Remote-Docker-Setup) for detailed certificate generation instructions.

---

## Connection Verification

When you save a host, DockMon automatically tests the connection.

### Possible Results

**Success**
- Host appears in the host list
- Shows "Online" status with green indicator
- Containers immediately visible in dashboard

**Error: "Connection refused"**
- Docker daemon is not listening on that port
- Firewall blocking the connection
- Wrong IP address or port
- See [Troubleshooting](Troubleshooting#connection-refused-to-remote-host)

**Error: "Certificate verification failed"**
- Certificates don't match
- Wrong CA, client cert, or client key
- Certificates expired
- See [Troubleshooting](Troubleshooting#certificate-verification-failed)

**Error: "Timeout"**
- Host is unreachable
- Network issues
- Docker daemon is slow to respond

If the connection fails, the host is **not added** and you'll see an error message explaining what went wrong.

---

## Editing a Host

### Update Host Details

1. Navigate to **Hosts** in the sidebar
2. Find the host in the table
3. Click the **Edit** icon in the Actions column
4. Modify any fields
5. Click **"Save"**
6. DockMon will test the new connection automatically

**Note:**
- For Agent hosts, the URL cannot be changed (managed by the agent)
- Editing a host **does NOT** affect its containers. Container data and auto-restart settings are preserved.

### Common Edits

**Rename host:**
- Update the name field
- Save

**Update certificates (mTLS hosts):**
- Paste new CA, client cert, or client key
- Save (connection is tested automatically)

---

## Removing a Host

### Delete a Host

1. Navigate to **Hosts** in the sidebar
2. Find the host in the table
3. Click the **Delete** icon in the Actions column
4. Confirm deletion

**Warning:** This will:
- Remove the host from DockMon
- Stop monitoring its containers
- **Delete alert rules** specific to that host's containers
- **NOT** affect the actual Docker host (it continues running normally)

**For Agent hosts:** The agent will detect disconnection and attempt to reconnect. Either:
- Stop/remove the agent on the remote host, or
- The agent will fail to reconnect (token is invalidated)

**What happens to containers:**
- Container data is removed from DockMon
- Containers continue running on the host
- Auto-restart configurations are lost
- You can re-add the host later (starts fresh)

---

## Viewing Host Details

### Opening Host Details

**Default behavior** (Simplified Workflow enabled):
- Click on a host card in the Dashboard to open the full host details modal

**Alternative behavior** (Simplified Workflow disabled):
- Click on a host card to open the drawer (side panel)
- The drawer provides quick access to host information

**Toggle workflow**: Settings → Dashboard → Simplified Workflow

### Host Details Modal

The host details modal provides comprehensive information about a specific host.

#### KPI Cards (Header)

At the top of the modal, four KPI cards show:
- **Total Containers** - Total number of containers on this host
- **Running** (green) - Number of running containers
- **Stopped** - Number of stopped/exited containers
- **Alerts** - Number of active alerts for this host

#### Overview Tab

**Left Column:**

**Host Information**
- **Address**: Docker connection URL (unix socket, TCP address, or agent)
- **Connection Type**: Local, Agent, or Remote (mTLS)
- **OS**: Operating system version
- **Docker Version**: Docker daemon version
- **CPU**: Number of CPU cores
- **Memory**: Total system memory

**Agent Information** (for Agent hosts)
- **Agent Version**: Version of the DockMon Agent
- **Status**: Online/Offline
- **Last Seen**: Last heartbeat timestamp

**Tags**
- View all tags assigned to this host
- Click "+ Edit" to add/remove tags
- Tags help organize hosts and can be used for filtering and alert targeting
- Host tags also control which groups can see the host — see [Host Visibility](Host-Visibility)

**Recent Events**
- Last 3 events for this host
- Shows timestamp, severity, and event title
- Click the Events tab for full event history

**Right Column:**

**Stats** - Performance metrics for the host:
- **CPU Usage**: Current CPU percentage with chart
- **Memory Usage**: Current memory usage with chart
- **Network Traffic**: Current network throughput (bytes/sec) with chart

By default, charts show **live** data (real-time WebSocket stream, last few minutes only). When **historical stats persistence** is enabled (Settings → System), a time-range selector appears above the charts (5m / 1h / 24h / 7d / 30d / 60d / 90d) and the charts can render historical data at any of those depths. Older data is downsampled into cascade tiers, so even 90-day views render quickly.

For agent-based hosts, historical charts require **agent v1.0.8 or newer**. Older agents continue to deliver live stats but won't contribute to history.

#### Containers Tab

Displays the full container table filtered to show only containers running on this host.

**Features:**
- All standard container table functionality
- Start/stop/restart individual containers
- View container details
- Bulk select and perform batch operations
- Sort and filter containers
- View container stats, logs, and events

See [Container Operations](Container-Operations) for detailed container management.

#### Events Tab

Comprehensive event history for this host with advanced filtering and export.

**Filtering Options:**
- **Time Range**: Last 1 hour, 6 hours, 12 hours, 24 hours, 48 hours, 7 days, 30 days, or All time
- **Severity**: Filter by critical, error, warning, or info
- **Category**: Filter by container, host, system, network, or volume events
- **Container**: Search and select specific containers to view their events
- **Search**: Free-text search across event title, message, and container name

**Actions:**
- **Export CSV**: Download filtered events as CSV file
- **Sort Order**: Toggle between newest first (default) and oldest first
- **Reset**: Clear all filters and return to defaults

**Event Display:**
- Shows timestamp, severity (color-coded), and event details
- Expandable rows with full event information
- Event count footer shows total matching events

See [Event Viewer](Event-Viewer) for more on working with events.

---

## Host Status Indicators

Hosts show their current status in the dashboard:

### Online
- Successfully connected to Docker daemon
- Monitoring active
- Containers visible

### Offline
- Cannot connect to Docker daemon
- Host may be down, or network issues
- Containers not visible until reconnected

### Error
- Connection issues
- Authentication failures
- Certificate problems (mTLS)
- Agent disconnected

**Hover over the status** to see detailed error messages.

---

## Host Connection Types

DockMon indicates the connection type and security level of each host:

### Local (Secure)
- Local Docker via Unix socket
- No network exposure

### Agent (Secure)
- Connected via DockMon Agent
- Outbound-only connection from remote host
- No ports exposed on remote host

### Remote/mTLS (Secure)
- Remote Docker with mTLS (port 2376 with certificates)
- Requires firewall/port configuration

### Insecure
- Remote Docker without TLS (port 2375)
- **Not recommended for production!**

---

## Managing Multiple Hosts

### Best Practices

**Naming convention:**
```
Production-WebServer
Production-Database
Staging-WebServer
Dev-LocalDocker
HomeNAS-Docker
```

**Organize by:**
- Environment (Production, Staging, Dev)
- Location (Site1, Site2, Remote, Local)
- Purpose (Web, Database, Storage)

**Agent management:**
- Use Docker deployment for easy updates
- Agent self-update available for systemd deployments
- Monitor agent version in host details

**Monitoring strategy:**
- Critical hosts: Enable auto-restart and alerts
- Development hosts: Monitor only, no auto-restart
- Use [Alert Rules](Alert-Rules) to target specific hosts

---

## Migrating from mTLS to Agent

If you have existing mTLS hosts and want to migrate to Agent:

1. Install the DockMon Agent on the remote host
2. Register with a new token
3. DockMon automatically detects the same Docker engine
4. You'll be prompted to migrate the existing host
5. All container settings (tags, auto-restart, etc.) are preserved
6. The old mTLS host is marked as replaced

**Benefits of migrating:**
- No more certificate management
- Works through NAT/firewalls
- More reliable updates (network-resilient)
- Simpler troubleshooting

---

## Auto-Configuration Features

### First Run Auto-Setup

When DockMon starts for the first time:
1. Detects local Docker socket
2. Automatically adds "Local Docker" host
3. Begins monitoring immediately
4. No manual configuration needed!

**What if local Docker wasn't auto-added?**

This is rare, but you can add it manually:
1. Click "Add Host"
2. Name: `Local Docker`
3. URL: `unix:///var/run/docker.sock`
4. Leave certificates empty
5. Save

---

## Host Limits

**Maximum hosts:** Unlimited - no hard limit

**Performance:**
- DockMon uses async I/O for efficient multi-host monitoring
- Agent hosts are particularly efficient (push-based updates)
- Each host is checked independently in the monitoring loop
- Tested with 10+ hosts without performance issues
- Performance depends on:
  - Polling interval (default: 10 seconds)
  - Number of containers per host
  - Network latency to remote hosts
  - Available system resources (CPU, RAM)

**Scaling recommendations:**
- Typical deployment: 10-50 hosts works well
- Agent hosts scale better than mTLS hosts
- If monitoring 100+ hosts, consider:
  - Increasing polling interval (30-60 seconds)
  - Allocating more RAM to DockMon container
  - Using faster storage for database
  - Monitoring DockMon resource usage

---

## Troubleshooting

### Agent Host Shows Offline

**Possible causes:**
1. Agent container/service stopped
2. Network connectivity issues
3. DockMon server unreachable from agent
4. WebSocket connection blocked by proxy

**Solutions:**
1. Check agent status:
   ```bash
   # Docker
   docker logs dockmon-agent

   # Systemd
   journalctl -u dockmon-agent -f
   ```

2. Verify agent can reach DockMon:
   ```bash
   curl -I https://your-dockmon-server.com/api/health
   ```

3. Check for WebSocket issues (reverse proxy):
   - Ensure `/api/agent/ws` allows WebSocket upgrades
   - See [Reverse Proxy Deployment](Reverse-Proxy-Deployment)

### mTLS Host Shows Offline But Docker Is Running

**Possible causes:**
1. Network connectivity issues
2. Firewall blocking port 2376
3. Docker daemon not listening on TCP
4. Certificates expired or invalid

**Solutions:**
1. Test connectivity: `telnet [host-ip] 2376`
2. Check Docker logs on remote host: `journalctl -u docker`
3. Verify Docker is listening: `ss -tlnp | grep 2376`
4. Regenerate certificates if needed

### Can't Add Local Docker

**Error:** "Permission denied" or "Cannot connect to Docker socket"

**Solutions:**
1. Verify Docker socket is mounted:
   ```bash
   docker inspect dockmon | grep docker.sock
   ```

2. Check socket permissions:
   ```bash
   ls -l /var/run/docker.sock
   ```

3. Restart DockMon:
   ```bash
   docker compose restart
   ```

### Host Keeps Disconnecting

**Possible causes:**
1. Network instability
2. Docker daemon restarting frequently
3. Agent crashes (check logs)
4. Firewall rules changing
5. Certificate issues (mTLS)

**Solutions:**
1. Check network stability: `ping [host-ip]`
2. Check Docker daemon logs for crashes
3. Check agent logs for errors
4. Verify firewall rules are persistent
5. Check certificate expiration dates (mTLS)

For more troubleshooting, see [Troubleshooting](Troubleshooting).

---

## Next Steps

- [Remote Docker Setup](Remote-Docker-Setup) - Agent installation and mTLS configuration
- [Container Operations](Container-Operations) - Manage containers on your hosts
- [Alert Rules](Alert-Rules) - Set up alerts for specific hosts
- [Security Guide](Security-Guide) - Best practices for host security
