# Remote Docker Setup

Monitor Docker hosts on remote servers using the DockMon Agent (recommended) or mTLS.

## Quick Comparison

| Feature | Agent (Recommended) | mTLS (Legacy) |
|---------|---------------------|---------------|
| Setup complexity | Simple - run one command | Complex - certificates + Docker config |
| Firewall/ports | None - outbound only | Must open port 2376 |
| NAT/firewall friendly | Yes | No |
| Certificate management | None | Must generate and rotate |
| Network resilience | High - agent completes operations | Lower - depends on connection |
| Update reliability | Operations complete even if connection drops | May fail mid-operation |

**Recommendation:** Use the DockMon Agent for all new remote host setups.

---

## DockMon Agent Setup (Recommended)

The DockMon Agent is a lightweight service that runs on your remote Docker host and connects back to your DockMon server. This is the **recommended approach** for monitoring remote hosts.

### Why Use the Agent?

- **No firewall configuration** - Agent connects outbound to DockMon
- **Works through NAT** - Perfect for home labs and cloud instances
- **No certificates to manage** - Token-based authentication
- **Network-resilient operations** - Updates complete even if connection drops
- **Simple setup** - One command to install

### Prerequisites

- Docker installed on the remote host (for container deployment), OR
- Linux system with systemd (for bare-metal deployment)
- Network access from remote host to your DockMon server (outbound HTTPS)

### Step 1: Generate Registration Token

1. In DockMon, go to **Hosts** in the sidebar
2. Click **"Add Host"**
3. Select the **"Agent"** tab
4. Click **"Generate Token"**
5. Copy the installation command shown

The token is valid for **15 minutes** and can only be used once.

### Step 2: Install the Agent

Choose your preferred deployment method:

#### Option A: Docker Container (Recommended)

Run on your remote host:

```bash
docker run -d \
  --name dockmon-agent \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -e DOCKMON_URL=https://your-dockmon-server.com \
  -e DOCKMON_TOKEN=your-registration-token \
  ghcr.io/darthnorse/dockmon-agent:0.7.0
```

**Environment Variables:**
- `DOCKMON_URL` - Your DockMon server URL (required)
- `DOCKMON_TOKEN` - Registration token from Step 1 (required for first run)

**Notes:**
- The token is only needed for initial registration
- After registration, the agent stores credentials locally
- The agent will auto-reconnect if connection is lost

#### Option B: Systemd Service (Bare Metal)

For hosts without Docker or where you prefer a system service:

```bash
# Download binary (choose your architecture)
# For amd64:
curl -L https://github.com/darthnorse/dockmon/releases/download/agent-v0.7.0/dockmon-agent-linux-amd64 \
  -o /usr/local/bin/dockmon-agent

# For arm64:
curl -L https://github.com/darthnorse/dockmon/releases/download/agent-v0.7.0/dockmon-agent-linux-arm64 \
  -o /usr/local/bin/dockmon-agent

# Make executable
chmod +x /usr/local/bin/dockmon-agent

# Create systemd service file
cat > /etc/systemd/system/dockmon-agent.service << 'EOF'
[Unit]
Description=DockMon Agent
After=network.target docker.service
Wants=docker.service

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

# Enable and start
systemctl daemon-reload
systemctl enable --now dockmon-agent
```

**Check status:**
```bash
systemctl status dockmon-agent
journalctl -u dockmon-agent -f
```

### Step 3: Verify Connection

Once the agent connects successfully:

1. The host automatically appears in DockMon's host list
2. Status shows "Online" with an agent indicator
3. All containers on that host are immediately visible
4. You can perform all operations (start, stop, update, etc.)

### Agent Updates

**Docker deployment:** Update the agent by pulling the new image:
```bash
docker pull ghcr.io/darthnorse/dockmon-agent:latest
docker stop dockmon-agent && docker rm dockmon-agent
# Re-run the docker run command (token not needed - credentials are persisted)
```

**Systemd deployment:** DockMon can trigger self-updates for systemd agents. Check the agent version in host details.

### Troubleshooting Agent

**Agent won't connect:**
```bash
# Check agent logs
docker logs dockmon-agent  # Docker
journalctl -u dockmon-agent -f  # Systemd

# Verify network connectivity
curl -I https://your-dockmon-server.com/api/health
```

**"websocket: bad handshake" error:**
- Your reverse proxy may not be forwarding WebSocket connections
- Ensure `/api/agent/ws` allows WebSocket upgrades
- See [Reverse Proxy Deployment](Reverse-Proxy-Deployment)

**Token expired:**
- Generate a new token in DockMon
- Tokens are valid for 15 minutes

---

## mTLS Setup (Legacy)

> **Note:** mTLS setup is more complex than the Agent approach and is only recommended when you cannot install the Agent on the remote host.

If you cannot use the Agent (e.g., corporate policy, cannot install software), you can connect directly to the Docker daemon using mutual TLS (mTLS).

### Security Warning

**NEVER expose Docker's API without TLS!**

Exposing Docker's API without TLS gives anyone who can reach the port **COMPLETE control** over your host system. They can:
- Run any container with host privileges
- Access all files on your system
- Install cryptocurrency miners
- Compromise your entire network

**Always use mTLS (mutual TLS) for production systems.**

### Prerequisites

- Docker installed on the remote host
- Port 2376 accessible from DockMon server
- OpenSSL installed for certificate generation

### Quick Setup with Script

We provide an automated script that generates certificates and provides platform-specific configuration instructions.

On your **remote Docker host**:

```bash
# Download the script
curl -sSL https://raw.githubusercontent.com/darthnorse/dockmon/main/scripts/setup-docker-mtls.sh -o setup-docker-mtls.sh

# Make it executable
chmod +x setup-docker-mtls.sh

# Run with default settings
./setup-docker-mtls.sh

# Or with custom hostname/IP
./setup-docker-mtls.sh --host myserver.local --ip 192.168.1.100
```

### What the Script Does

1. **Checks for existing certificates** (unRAID 7.x generates them automatically)
2. Generates Certificate Authority (CA) if needed
3. Generates server certificates if needed
4. Generates client certificates if needed
5. Detects your system type (systemd, unRAID, Synology, etc.)
6. Shows **exact commands** to configure Docker for your system
7. Creates configuration files ready to use

**Note for unRAID users:**
- **unRAID 7.x** (fresh install): Certificates are auto-generated in `/boot/config/docker-tls/`
- **unRAID 6.x** (upgraded): May have certificates in `/boot/config/docker/certs/`
- The script automatically detects and uses existing certificates

### Manual Configuration

The script is **non-destructive** - it generates everything but doesn't modify your Docker daemon.

**You must manually:**
1. Follow the platform-specific instructions the script provides
2. Apply the Docker daemon configuration
3. Restart Docker service
4. Open port 2376 in your firewall
5. Copy certificate contents to DockMon

### Add mTLS Host in DockMon

#### Step 1: Get Certificate Contents

On the **remote host**, display the certificate contents:

```bash
# Show CA certificate
cat ~/.docker/certs/ca.pem

# Show client certificate
cat ~/.docker/certs/client-cert.pem

# Show client key
cat ~/.docker/certs/client-key.pem
```

Copy each certificate's full content (including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines).

#### Step 2: Add Host in DockMon

1. In DockMon, go to **Hosts**
2. Click **"Add Host"**
3. Select **"Manual"** tab
4. Enter:
   - **Name:** Descriptive name (e.g., "Production Server")
   - **URL:** `tcp://[remote-ip]:2376`
   - **CA Certificate:** Paste the **entire contents** of `ca.pem`
   - **Client Certificate:** Paste the **entire contents** of `client-cert.pem`
   - **Client Key:** Paste the **entire contents** of `client-key.pem`
5. Click **"Test Connection"**
6. If successful, click **"Save"**

### Platform-Specific Guides

The setup script auto-detects and provides instructions for:

#### Tested Platforms
- **Linux with systemd** (Ubuntu, Debian, RHEL, Fedora, CentOS)
- **unRAID** (6.9+)

#### Untested (Use with Caution)
- **Synology DSM**
- **QNAP**
- **TrueNAS**
- **Alpine Linux** (OpenRC)

**Note for Alpine Linux users:** DockMon v2 uses Alpine 3.x with OpenSSL 3.x, which has stricter certificate validation. Ensure your mTLS certificates include proper Subject Alternative Names (SANs) for hostname/IP matching.

### mTLS Troubleshooting

#### Connection Refused

**Error:**
```
Failed to establish connection: [Errno 111] Connection refused
```

**Solutions:**
1. Verify Docker is listening:
   ```bash
   ss -tlnp | grep docker
   # Should show: 0.0.0.0:2376
   ```

2. Check firewall:
   ```bash
   sudo ufw status
   sudo iptables -L
   ```

3. Test connectivity from DockMon:
   ```bash
   docker exec dockmon telnet [remote-ip] 2376
   ```

#### Certificate Verification Failed

**Error:**
```
SSL: CERTIFICATE_VERIFY_FAILED
```

**Solutions:**
1. Verify you're using matching certificates (CA, cert, key)
2. Check certificate wasn't regenerated on remote host
3. Verify certificate hasn't expired
4. Ensure hostname/IP matches certificate SAN

**v2-specific:** DockMon v2 uses Alpine Linux with OpenSSL 3.x, which enforces stricter certificate validation:
- Certificates **must** include Subject Alternative Names (SANs)
- Hostname/IP in DockMon URL must match certificate SAN entries
- If upgrading from v1, you may need to regenerate certificates with proper SANs
- Use the setup script which automatically generates OpenSSL 3.x-compatible certificates

#### Docker Won't Start After Configuration

**Error:**
```
Failed to start docker.service
```

**Solutions:**
1. Check Docker logs:
   ```bash
   sudo journalctl -u docker -n 50
   ```

2. Verify certificate permissions:
   ```bash
   ls -l /etc/docker/certs/
   # Keys should be mode 400 or 600
   ```

3. Check configuration syntax:
   ```bash
   sudo dockerd --validate
   ```

4. Revert configuration and restart:
   ```bash
   sudo rm /etc/systemd/system/docker.service.d/override.conf
   sudo systemctl daemon-reload
   sudo systemctl restart docker
   ```

#### unRAID: Missing Unix Socket

**Error:**
```
Docker daemon... Failed.
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
```

**Cause:** The `DOCKER_OPTS` in `/boot/config/docker.cfg` is missing the unix socket.

**Solution:**
Ensure your `DOCKER_OPTS` includes **both** the unix socket and tcp socket:

```bash
DOCKER_OPTS="-H unix:///var/run/docker.sock -H tcp://0.0.0.0:2376 --tlsverify --tlscacert=/boot/config/docker-tls/ca.pem --tlscert=/boot/config/docker-tls/server-cert.pem --tlskey=/boot/config/docker-tls/server-key.pem"
```

### Security Best Practices for mTLS

#### Required
- Always use mTLS for remote connections
- Never expose Docker API without TLS
- Use firewall rules to restrict access to specific IPs
- Monitor Docker logs for unauthorized access attempts

#### Recommended
- Rotate certificates every 90-365 days
- Use strong passphrases for certificate keys
- Store private keys securely (never commit to git)
- Use VPN for additional security layer
- Enable Docker audit logging
- **Consider migrating to Agent** for simpler security model

#### Network Security
```
Internet → [Firewall] → [VPN (optional)] → Docker port 2376 → Docker daemon
```

Recommended firewall rules:
```bash
# Allow only from DockMon server
sudo ufw allow from [dockmon-ip] to any port 2376

# Or use IP whitelist
sudo iptables -A INPUT -p tcp --dport 2376 -s [dockmon-ip] -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 2376 -j DROP
```

---

## Migrating from mTLS to Agent

If you have existing mTLS hosts, we recommend migrating to the Agent for simpler management.

### Migration Steps

1. **Install the Agent** on the remote host (see Agent Setup above)
2. **Register with a token** from DockMon
3. **DockMon detects the same Docker engine** (via engine ID)
4. **Confirm migration** when prompted
5. **All settings are preserved:**
   - Container tags
   - Auto-restart configurations
   - Health check settings
   - Alert rules

### After Migration

- The old mTLS host entry is marked as replaced
- You can delete it after confirming the Agent works
- No need to reconfigure anything - settings migrate automatically

### Benefits of Migrating

- No more certificate rotation
- No firewall ports to maintain
- Works through NAT
- More reliable container updates
- Simpler troubleshooting

---

## Insecure Setup (Development Only)

> **Warning:** ONLY use this for isolated test environments!

### Prerequisites
- Isolated network (no internet exposure)
- Test/development environment only
- You understand the security risks

### Linux with systemd

1. Create systemd override:
   ```bash
   sudo systemctl edit docker
   ```

2. Add configuration:
   ```ini
   [Service]
   ExecStart=
   ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375
   ```

3. Restart Docker:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart docker
   ```

### Add to DockMon

Use URL: `tcp://192.168.1.100:2375` (note port **2375**, not 2376)

Leave all certificate fields empty.

---

## Next Steps

- [Managing Hosts](Managing-Hosts) - Complete host management guide
- [Reverse Proxy Deployment](Reverse-Proxy-Deployment) - Configure proxy for Agent WebSocket
- [Security Guide](Security-Guide) - Comprehensive security best practices
- [Troubleshooting](Troubleshooting) - Common issues and solutions
