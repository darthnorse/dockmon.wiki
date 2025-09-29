# Notifications

Configure multi-channel notifications to get alerts when containers go down or experience issues.

## Supported Services

- 🟦 **Discord** - Discord webhooks
- 💬 **Slack** - Slack incoming webhooks
- ✈️ **Telegram** - Telegram bot API
- 📱 **Pushover** - Pushover push notifications

## Adding a Notification Channel

### Step 1: Create Channel in DockMon

1. Go to **Notifications** page
2. Click **"Add Channel"** button
3. Fill in details:
   - **Name:** Descriptive name (e.g., "Production Alerts Discord")
   - **Type:** Select service (Discord, Slack, Telegram, Pushover)
   - **Configuration:** Enter service-specific details (see below)
   - **Enabled:** Check to activate
4. Click **"Test"** to verify configuration
5. Click **"Save"**

### Step 2: Link to Alert Rule

Notification channels are used by Alert Rules. See [Alert Rules](Alert-Rules) for how to link channels to alerts.

---

## Discord Setup

Discord webhooks are the easiest way to get alerts in Discord channels.

### Create Discord Webhook

1. **Open Discord** and go to your server
2. **Right-click on a channel** → **Edit Channel**
3. Go to **Integrations** → **Webhooks**
4. Click **"Create Webhook"** or **"New Webhook"**
5. **Customize:**
   - Name: `DockMon` (or your preference)
   - Avatar: Optional custom icon
   - Channel: Select where alerts should appear
6. **Copy the Webhook URL** (looks like `https://discord.com/api/webhooks/...`)
7. Click **"Save"**

### Add to DockMon

1. In DockMon, go to **Notifications** page
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Production Discord` (or your preference)
   - **Type:** `Discord`
   - **Webhook URL:** Paste the URL you copied
   - **Enabled:** ✅ Checked
4. Click **"Test"** - you should see a test message in Discord
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Discord Alerts",
  "type": "discord",
  "config": {
    "webhook_url": "https://discord.com/api/webhooks/1234567890/AbCdEfGhIjKlMnOpQrStUvWxYz"
  },
  "enabled": true
}
```

### Discord Message Format

DockMon sends formatted Discord embeds with:
- **Color coding:** 🔴 Red for errors, 🟢 Green for recovery
- **Container name** and status
- **Host information**
- **Timestamp**
- **Alert rule name**

---

## Slack Setup

Slack incoming webhooks allow DockMon to post messages to Slack channels.

### Create Slack Webhook

1. **Go to Slack API:** https://api.slack.com/apps
2. Click **"Create New App"** → **"From scratch"**
3. **App Name:** `DockMon`
4. **Workspace:** Select your workspace
5. Click **"Create App"**
6. In the left sidebar, click **"Incoming Webhooks"**
7. **Toggle "Activate Incoming Webhooks"** to ON
8. Scroll down and click **"Add New Webhook to Workspace"**
9. **Select a channel** where alerts should appear
10. Click **"Allow"**
11. **Copy the Webhook URL** (looks like `https://hooks.slack.com/services/...`)

### Add to DockMon

1. In DockMon, go to **Notifications** page
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Slack Alerts` (or your preference)
   - **Type:** `Slack`
   - **Webhook URL:** Paste the URL you copied
   - **Enabled:** ✅ Checked
4. Click **"Test"** - you should see a test message in Slack
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Slack Alerts",
  "type": "slack",
  "config": {
    "webhook_url": "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXX"
  },
  "enabled": true
}
```

---

## Telegram Setup

Telegram requires a bot token and chat ID.

### Step 1: Create Telegram Bot

1. **Open Telegram** and search for `@BotFather`
2. Start a chat and send `/newbot`
3. **Choose a name** for your bot (e.g., `DockMon Alerts`)
4. **Choose a username** (must end in `bot`, e.g., `dockmon_alerts_bot`)
5. **Copy the bot token** (looks like `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

### Step 2: Get Chat ID

**Option A: Use a User Chat**
1. Search for `@userinfobot` in Telegram
2. Start a chat with it
3. It will reply with your **user ID** (e.g., `123456789`)

**Option B: Use a Group Chat**
1. Create a new group in Telegram
2. Add your bot to the group
3. Add `@userinfobot` to the group
4. The bot will display the **group chat ID** (looks like `-987654321`)
5. Remove `@userinfobot` from the group

### Add to DockMon

1. In DockMon, go to **Notifications** page
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Telegram Alerts`
   - **Type:** `Telegram`
   - **Bot Token:** Paste bot token from BotFather
   - **Chat ID:** Paste your user ID or group chat ID
   - **Enabled:** ✅ Checked
4. Click **"Test"** - you should receive a test message in Telegram
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Telegram Alerts",
  "type": "telegram",
  "config": {
    "bot_token": "123456789:ABCdefGHIjklMNOpqrsTUVwxyz",
    "chat_id": "123456789"
  },
  "enabled": true
}
```

---

## Pushover Setup

Pushover provides reliable push notifications to iOS, Android, and desktop.

### Step 1: Create Pushover Account

1. **Sign up** at https://pushover.net
2. **Download the Pushover app** on your device
3. Log in to the app with your account

### Step 2: Create Application

1. **Go to:** https://pushover.net/apps/build
2. Click **"Create an Application/API Token"**
3. Fill in:
   - **Name:** `DockMon`
   - **Type:** Application
   - **Description:** Docker container monitoring alerts
   - **URL:** `https://github.com/darthnorse/dockmon` (optional)
4. Accept terms and click **"Create Application"**
5. **Copy the API Token/Key** (looks like `azGDORePK8gMaC0QOYAMyEEuzJnyUi`)

### Step 3: Get User Key

1. On your Pushover dashboard, you'll see **"Your User Key"**
2. **Copy the user key** (looks like `uQiRzpo4DXghDmr9QzzfQu27cmVRsG`)

### Add to DockMon

1. In DockMon, go to **Notifications** page
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Pushover Alerts`
   - **Type:** `Pushover`
   - **App Token:** Paste application API token
   - **User Key:** Paste your user key
   - **Enabled:** ✅ Checked
4. Click **"Test"** - you should receive a push notification
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Pushover Alerts",
  "type": "pushover",
  "config": {
    "app_token": "azGDORePK8gMaC0QOYAMyEEuzJnyUi",
    "user_key": "uQiRzpo4DXghDmr9QzzfQu27cmVRsG"
  },
  "enabled": true
}
```

---

## Custom Alert Templates

Customize the message format for all notification channels.

### Available Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{CONTAINER_NAME}` | Container name | `nginx-proxy` |
| `{CONTAINER_ID}` | Short container ID (12 chars) | `a1b2c3d4e5f6` |
| `{HOST_NAME}` | Docker host name | `Production Server` |
| `{HOST_ID}` | Host identifier | `host_123` |
| `{OLD_STATE}` | Previous container state | `running` |
| `{NEW_STATE}` | Current container state | `exited` |
| `{IMAGE}` | Docker image name | `nginx:latest` |
| `{TIMESTAMP}` | Full timestamp | `2025-09-29 14:23:45` |
| `{TIME}` | Time only | `14:23:45` |
| `{DATE}` | Date only | `2025-09-29` |
| `{RULE_NAME}` | Alert rule that triggered | `Critical Containers` |
| `{RULE_ID}` | Alert rule ID | `rule_456` |
| `{TRIGGERED_BY}` | What triggered the alert | `state_monitor` |
| `{EVENT_TYPE}` | Docker event type | `container_die` |
| `{EXIT_CODE}` | Container exit code | `137` |

### Default Template

```markdown
🚨 **DockMon Alert**

**Container:** `{CONTAINER_NAME}`
**Host:** {HOST_NAME}
**State Change:** `{OLD_STATE}` → `{NEW_STATE}`
**Image:** {IMAGE}
**Time:** {TIMESTAMP}
**Rule:** {RULE_NAME}
```

### Example Templates

**Simple:**
```
Alert: {CONTAINER_NAME} on {HOST_NAME} changed from {OLD_STATE} to {NEW_STATE}
```

**Detailed:**
```
🔴 Container Alert

Container: {CONTAINER_NAME} ({CONTAINER_ID})
Host: {HOST_NAME}
Status: {OLD_STATE} → {NEW_STATE}
Image: {IMAGE}
Time: {TIMESTAMP}
Triggered by: {RULE_NAME}
```

**Minimal:**
```
{CONTAINER_NAME}: {NEW_STATE} at {TIME}
```

### Customize Template

1. Go to **Notifications** page
2. Click **"Message Template"** tab
3. Edit the template using variables above
4. Preview with **"Preview"** button
5. **"Save"** changes

All notification channels will use this template.

---

## Testing Notifications

### Test a Channel

1. Go to **Notifications** page
2. Find the channel you want to test
3. Click the **"Test"** button
4. You should receive a test notification

### Test Message Content

Test messages include:
- ✅ DockMon branding
- 📋 "This is a test notification" message
- 🕐 Current timestamp
- 🔧 Channel configuration confirmation

### Troubleshooting Tests

**No notification received?**
- Verify webhook URL / credentials are correct
- Check channel is **Enabled**
- For Discord: Verify channel permissions
- For Telegram: Verify bot is in the chat
- For Pushover: Verify app is installed and logged in

**Error messages:**
- `401 Unauthorized` - Invalid credentials
- `404 Not Found` - Webhook URL is incorrect
- `429 Too Many Requests` - Rate limited, wait and try again
- `Network error` - Check internet connection

---

## Managing Notification Channels

### Edit a Channel

1. Go to **Notifications** page
2. Click the **Edit** icon (✏️) on the channel
3. Modify configuration
4. **Test** to verify changes
5. **Save**

### Disable a Channel

1. Go to **Notifications** page
2. Click the **Edit** icon on the channel
3. Uncheck **"Enabled"**
4. **Save**

The channel will stop sending notifications but remains configured.

### Delete a Channel

⚠️ **Warning:** If alert rules use ONLY this channel, those rules will also be deleted.

1. Go to **Notifications** page
2. Click the **Delete** icon (🗑️) on the channel
3. Review which alert rules will be affected
4. Confirm deletion

**What happens:**
- Channel is deleted
- Alert rules using ONLY this channel are deleted
- Alert rules with multiple channels have this channel removed

---

## Best Practices

### Channel Organization

**Separate channels by priority:**
- `Critical Alerts` - Production containers
- `Warning Alerts` - Non-critical containers
- `Info Alerts` - General notifications

**Separate channels by team:**
- `DevOps Team` - Infrastructure alerts
- `Dev Team` - Application alerts
- `Management` - Summary notifications

### Rate Limiting

To avoid notification spam:
- Use [Alert Rules](Alert-Rules) with **cooldown periods** (e.g., 15 minutes)
- Use [Blackout Windows](Blackout-Windows) for maintenance periods
- Group related containers in the same alert rule

### Alert Fatigue

Prevent alert fatigue by:
- Only alerting on **critical** state changes
- Using **appropriate cooldown** periods
- Testing alert rules before enabling
- Regularly reviewing and tuning alert rules

---

## Next Steps

- [Alert Rules](Alert-Rules) - Create rules to trigger these notifications
- [Blackout Windows](Blackout-Windows) - Schedule quiet hours
- [Configuration](Configuration) - Advanced notification settings