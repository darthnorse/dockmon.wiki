# First Time Setup

Complete initial configuration after installing DockMon.

## 1. Initial Login

### Access DockMon

Open your browser and navigate to:
```
https://localhost:8001
```
or
```
https://[your-server-ip]:8001
```

⚠️ **SSL Certificate Warning:** You'll see a security warning because DockMon uses a self-signed certificate. This is normal. Click "Advanced" and proceed.

### Login

**Default Credentials:**
- Username: `admin`
- Password: `dockmon123`

## 2. Change Password (Required)

⚠️ **You will be forced to change the password on first login.**

**Password Requirements:**
- Minimum 8 characters
- Mix of uppercase and lowercase
- Include numbers
- Include special characters (recommended)

**Example strong password:** `Dockm0n!Secur3`

### If You Forget Your Password

You can reset it from the command line:

```bash
# Auto-generate new password
docker exec dockmon python /app/backend/reset_password.py admin

# Set specific password
docker exec dockmon python /app/backend/reset_password.py admin --password YourNewPass123

# Interactive mode
docker exec -it dockmon python /app/backend/reset_password.py admin --interactive
```

## 3. Verify Local Docker Configuration

DockMon automatically configures local Docker monitoring on first run.

### Check Your Dashboard

You should see:
- ✅ **"Local Docker"** host listed
- ✅ All running containers visible
- ✅ Green "online" status indicator
- ✅ Real-time container updates

### If Local Docker Isn't Showing

This is rare, but if local Docker didn't auto-configure:

1. Click **"Add Host"** button
2. Enter:
   - **Name:** `Local Docker`
   - **URL:** `unix:///var/run/docker.sock`
   - Leave TLS fields empty
3. Click **"Test Connection"** then **"Save"**

## 4. Explore the Dashboard

Take a tour of the main interface:

### Top Bar
- **DockMon** logo (click to return to dashboard)
- **User menu** (top-right) - Account settings, logout
- **Mobile menu** (hamburger icon on mobile)

### Sidebar Navigation
- **Dashboard** - Main container view
- **Host Management** - Manage Docker hosts
- **Alert Rules** - Configure alerts
- **Notifications** - Set up notification channels
- **Settings** - Global settings

### Container Cards
Each container shows:
- **Status** - Running, stopped, exited
- **Host** - Which Docker host it's on
- **Actions** - Start, stop, restart buttons
- **Auto-restart toggle** - Enable automatic restart
- **View logs** - Container logs

### Widget System
- **Drag & Drop** - Rearrange widgets
- **Resize** - Drag corners to resize
- **Lock/Unlock** - Toggle edit mode (🔒 icon)

## 5. Configure Remote Hosts (Optional)

Want to monitor Docker on other servers?

### Prerequisites
- Remote Docker host accessible via network
- mTLS configured for security (highly recommended)

### Quick Add Remote Host

1. Go to **Host Management** page
2. Click **"Add Host"**
3. Enter host details:
   - **Name:** Descriptive name (e.g., "Production Server")
   - **URL:** `tcp://192.168.1.100:2376` (use port 2376 for TLS)
   - **TLS Certificates:** Paste CA cert, client cert, client key

For detailed instructions, see [Remote Docker Setup](Remote-Docker-Setup).

## 6. Set Up Notifications (Optional)

Get notified when containers go down.

### Step 1: Add Notification Channel

1. Go to **Notifications** page
2. Click **"Add Channel"**
3. Choose a service:
   - **Discord** - Requires webhook URL
   - **Slack** - Requires webhook URL
   - **Telegram** - Requires bot token and chat ID
   - **Pushover** - Requires app token and user key
4. Test the channel
5. Save

For detailed setup instructions, see [Notifications](Notifications).

### Step 2: Create Alert Rule

1. Go to **Alert Rules** page
2. Click **"Create Alert Rule"**
3. Configure:
   - **Name:** Descriptive name (e.g., "Critical Containers Down")
   - **Containers:** Select which containers to monitor
   - **Trigger Events:** When to alert (e.g., container_die, container_stop)
   - **Trigger States:** Alert on states (e.g., exited, dead)
   - **Notification Channels:** Select your notification channel(s)
   - **Cooldown:** Prevent alert spam (e.g., 15 minutes)
4. Enable and save

For detailed instructions, see [Alert Rules](Alert-Rules).

## 7. Configure Auto-Restart (Optional)

Automatically restart containers that crash.

### Enable for a Container

1. Find the container card on the dashboard
2. Click the **Auto-Restart toggle** (🔄 icon)
3. Container will automatically restart if it stops

### Configure Retry Settings

1. Go to **Settings** page
2. Under **Auto-Restart Settings:**
   - **Max Retries:** Number of restart attempts (0-10)
   - **Retry Delay:** Seconds between attempts (5-300)
3. Save settings

For more details, see [Auto-Restart](Auto-Restart).

## 8. Customize Global Settings

1. Go to **Settings** page
2. Configure:
   - **Polling Interval:** How often to check container status (default: 10s)
   - **Connection Timeout:** Docker API timeout (default: 10s)
   - **Auto-Restart:** Default retry settings
   - **Event Retention:** How long to keep event logs (default: 30 days)
3. Save changes

## 9. Security Recommendations

### Change Password Regularly
- Go to **Account** (user menu)
- Change password every 90 days

### Secure Docker Socket
⚠️ DockMon requires `/var/run/docker.sock` access, which provides root-equivalent access.

**Best practices:**
- Don't expose DockMon to the internet
- Use VPN for remote access
- Keep DockMon updated
- Monitor security audit logs

See [Security Guide](Security-Guide) for detailed recommendations.

### Enable Audit Logging
DockMon automatically logs:
- Login attempts
- Failed authentications
- Privileged actions (adding/removing hosts)
- Configuration changes

View audit logs in **Settings → Security Audit**

## 10. Optional Features

### Blackout Windows (Quiet Hours)
Suppress alerts during maintenance windows.

1. Go to **Notifications** page
2. Click **"Quiet Hours"** tab
3. Add blackout window:
   - **Name:** e.g., "Nightly Maintenance"
   - **Time:** Start and end times
   - **Days:** Which days of the week
4. Save

See [Blackout Windows](Blackout-Windows) for details.

### Custom Alert Templates
Customize notification messages.

1. Go to **Notifications** page
2. Click **"Message Template"** tab
3. Edit template using variables:
   - `{CONTAINER_NAME}` - Container name
   - `{HOST_NAME}` - Host name
   - `{OLD_STATE}` → `{NEW_STATE}` - State change
   - `{TIMESTAMP}` - When it happened
4. Save template

See [Notifications](Notifications) for all available variables.

## Troubleshooting Setup

### Can't Login After Password Change
Reset password via command line:
```bash
docker exec dockmon python /app/backend/reset_password.py admin --interactive
```

### Local Docker Not Showing Containers
1. Verify Docker socket is mounted: `docker inspect dockmon | grep docker.sock`
2. Check DockMon has access: `docker exec dockmon ls -l /var/run/docker.sock`
3. Restart DockMon: `docker compose restart`

### Notifications Not Working
1. Test the notification channel (click "Test" button)
2. Check alert rule is enabled
3. Verify container matches the alert rule pattern
4. Check cooldown period hasn't been triggered

For more help, see [Troubleshooting](Troubleshooting).

## Next Steps

Now that setup is complete:
- [Dashboard Overview](Dashboard) - Learn about all dashboard features
- [Managing Hosts](Managing-Hosts) - Add remote Docker hosts
- [Container Operations](Container-Operations) - Manage containers
- [Configuration](Configuration) - Advanced configuration options