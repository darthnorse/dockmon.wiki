# Notifications

Configure multi-channel notifications to get alerts when containers go down or experience issues.

## Supported Services

DockMon v2 supports the following notification channels:

- **Discord** - Discord webhooks
- **Slack** - Slack incoming webhooks
- **Telegram** - Telegram bot API
- **Pushover** - Pushover push notifications
- **Gotify** - Self-hosted notification server
- **Microsoft Teams** - Teams incoming webhooks
- **Google Chat** - Google Chat space incoming webhooks
- **ntfy** - Simple HTTP-based pub-sub notifications (self-hosted or ntfy.sh)
- **Webhook** - Custom HTTP endpoints for any service integration
- **SMTP** - Email notifications via SMTP

All channels support rich message formatting with container details, host information, alert context, and timestamps.

## Adding a Notification Channel

### Step 1: Create Channel in DockMon

1. Navigate to **Settings** in the sidebar
2. Scroll down to the **Notification Channels** section
3. Click **"Add Channel"** button
4. Fill in details:
   - **Name:** Descriptive name (e.g., "Production Alerts Discord")
   - **Type:** Select service (Telegram, Discord, Slack, Pushover, Gotify, Email/SMTP)
   - **Configuration:** Enter service-specific details (see below)
   - **Enabled:** Check to activate (enabled by default)
5. Click **"Test"** to verify configuration (optional but recommended)
6. Click **"Save"**

### Step 2: Link to Alert Rule

Notification channels must be linked to Alert Rules to receive notifications. When creating or editing an alert rule, select which notification channels should receive alerts. See [Alert Rules](Alert-Rules) for detailed instructions.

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

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Production Discord` (or your preference)
   - **Type:** `Discord`
   - **Webhook URL:** Paste the URL you copied
   - **Enabled:** Checked (default)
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
- **Color coding:** Red for errors, Green for recovery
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

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Slack Alerts` (or your preference)
   - **Type:** `Slack`
   - **Webhook URL:** Paste the URL you copied
   - **Enabled:** Checked (default)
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

## Microsoft Teams Setup

Microsoft Teams supports incoming webhooks for receiving notifications from external services.

> **Note:** Microsoft is deprecating Office 365 Connectors. While incoming webhooks still work, Microsoft recommends using **Workflows** (Power Automate) for new integrations. See [Microsoft's documentation](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) for details.

### Create Teams Webhook

**Option A: Incoming Webhook (Classic)**

1. **Open Microsoft Teams** and go to your team
2. **Click the three dots (...)** next to the channel name
3. Select **Connectors** (or **Manage channel** → **Connectors**)
4. Find **Incoming Webhook** and click **Configure**
5. **Enter a name:** `DockMon` (or your preference)
6. Optionally upload a custom icon
7. Click **Create**
8. **Copy the webhook URL** (looks like `https://xxx.webhook.office.com/webhookb2/...`)
9. Click **Done**

**Option B: Power Automate Workflow (Recommended)**

1. In Teams, click the three dots (...) next to the channel
2. Select **Workflows**
3. Choose **Post to a channel when a webhook request is received**
4. Follow the setup wizard
5. Copy the workflow webhook URL

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Teams Alerts` (or your preference)
   - **Type:** `Microsoft Teams`
   - **Webhook URL:** Paste the URL you copied
   - **Enabled:** Checked (default)
4. Click **"Test"** - you should see a test message in Teams
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Teams Alerts",
  "type": "teams",
  "config": {
    "webhook_url": "https://xxx.webhook.office.com/webhookb2/yyy/IncomingWebhook/zzz"
  },
  "enabled": true
}
```

### Message Format

DockMon sends messages using Teams' simple text format with Markdown support:
- **Bold text** renders correctly
- Code blocks are preserved
- Line breaks are maintained

### Troubleshooting

**400 Bad Request:**
- Verify the webhook URL is correct and complete
- Ensure the webhook hasn't been deleted in Teams
- Check the connector is still enabled

**No message appears:**
- Verify the channel has the Incoming Webhook connector enabled
- Check you're looking at the correct channel
- For Workflows: verify the workflow is enabled

---

## Google Chat Setup

Google Chat supports incoming webhooks that post messages into a **space**. DockMon ships a dedicated Google Chat channel because the generic [Webhook](#webhook-setup) channel does not work with Google Chat — Google Chat rejects any payload that does not contain `text`, `cards`, or `cardsV2` with a `400 Bad Request`.

> **Note:** Incoming webhooks are a **Google Workspace** feature. They are not available on personal/free Gmail accounts, and webhooks can only be added to spaces (not direct messages).

### Create Google Chat Webhook

1. **Open Google Chat** (mail.google.com/chat or the Chat app)
2. Open an existing **space** or create a new one (webhooks are not available in direct messages)
3. Click the **space name** at the top, then select **Apps & integrations**
4. Click **Manage webhooks** (or **Add webhooks** if none exist yet)
5. **Enter a name:** `DockMon` (or your preference), and optionally an avatar URL
6. Click **Save**
7. **Copy the webhook URL** (looks like `https://chat.googleapis.com/v1/spaces/AAAA.../messages?key=...&token=...`)

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Google Chat Alerts` (or your preference)
   - **Type:** `Google Chat`
   - **Webhook URL:** Paste the full URL you copied (must start with `https://chat.googleapis.com/` and include the `key` and `token` query parameters)
   - **Enabled:** Checked (default)
4. Click **"Test"** - you should see a test message in the Google Chat space
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Google Chat Alerts",
  "type": "google_chat",
  "config": {
    "webhook_url": "https://chat.googleapis.com/v1/spaces/AAAAAAAAAAA/messages?key=xxx&token=yyy"
  },
  "enabled": true
}
```

### Message Format

DockMon sends messages using Google Chat's `text` field with Markdown support:
- **Bold text** renders correctly (Google Chat uses single-asterisk `*bold*`; DockMon converts the template `**bold**` automatically)
- `Code` and line breaks are preserved
- Action links (e.g. "Update Now") are sent using Google Chat's `<url|text>` link syntax

### Troubleshooting

**400 Bad Request:**
- Verify the webhook URL is complete, including the `key` and `token` query parameters
- Make sure you are using the **Google Chat** channel type, not the generic Webhook channel (Google Chat requires a `text`/`cards`/`cardsV2` payload)

**"URL must start with https://chat.googleapis.com/":**
- You pasted a non-Google-Chat URL. Copy the URL from the space's **Apps & integrations → Webhooks** dialog

**No message appears:**
- Confirm the webhook still exists in the space (**Apps & integrations → Manage webhooks**)
- Check you are looking at the correct space

**Can't find the Webhooks option:**
- Incoming webhooks require a **Google Workspace** account; they are not available for personal Gmail accounts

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

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Telegram Alerts`
   - **Type:** `Telegram`
   - **Bot Token:** Paste bot token from BotFather
   - **Chat ID:** Paste your user ID or group chat ID
   - **Enabled:** Checked (default)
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

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Pushover Alerts`
   - **Type:** `Pushover`
   - **App Token:** Paste application API token
   - **User Key:** Paste your user key
   - **Enabled:** Checked (default)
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

## Gotify Setup

Gotify is a self-hosted notification server perfect for privacy-conscious users.

### Step 1: Install Gotify Server

**Using Docker (Recommended):**

```bash
docker run -d \
  --name gotify \
  -p 8080:80 \
  -v /path/to/gotify/data:/app/data \
  gotify/server
```

**Using Docker Compose:**

```yaml
version: "3"
services:
  gotify:
    image: gotify/server
    ports:
      - "8080:80"
    volumes:
      - /path/to/gotify/data:/app/data
    restart: unless-stopped
```

Access Gotify at `http://your-server-ip:8080`

Default credentials: `admin` / `admin` (change immediately!)

### Step 2: Create Gotify Application

1. **Log in to Gotify** web interface
2. Click **"Apps"** in the sidebar
3. Click **"Create Application"**
4. Enter:
   - **Name:** `DockMon`
   - **Description:** Docker container monitoring alerts
5. Click **"Create"**
6. **Copy the token** that appears (looks like `AaBbCcDd123456`)

⚠️ **Important:** The token is only shown once! Save it immediately.

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Gotify Alerts`
   - **Type:** `Gotify`
   - **Server URL:** Your Gotify server URL (e.g., `http://192.168.1.100:8080`)
   - **App Token:** Paste the token you copied
   - **Enabled:** Checked (default)
4. Click **"Test"** - you should see a notification in Gotify
5. Click **"Save"**

### Example Configuration

```json
{
  "name": "Gotify Alerts",
  "type": "gotify",
  "config": {
    "server_url": "http://192.168.1.100:8080",
    "app_token": "AaBbCcDd123456"
  },
  "enabled": true
}
```

### Priority Levels

Gotify notifications include priority levels:
- **Priority 5 (Normal):** Info messages, container starts/stops
- **Priority 8 (High):** Critical events, container crashes, OOM events

### Mobile App

Download the Gotify mobile app:
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=com.github.gotify)
- **F-Droid:** [F-Droid Store](https://f-droid.org/packages/com.github.gotify/)

Configure the app to point to your Gotify server URL.

---

## SMTP Setup (Email)

Send email notifications using any SMTP server (Gmail, Outlook, custom server, etc.).

### Gmail Setup (Recommended for Testing)

Gmail requires an **App Password** (not your regular password).

#### Step 1: Enable 2-Factor Authentication

1. Go to https://myaccount.google.com/security
2. Enable **2-Step Verification** if not already enabled

#### Step 2: Create App Password

1. Go to https://myaccount.google.com/apppasswords
2. Select:
   - **App:** Mail
   - **Device:** Other (Custom name) → Enter `DockMon`
3. Click **"Generate"**
4. **Copy the 16-character password** (looks like `abcd efgh ijkl mnop`)

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Email Alerts`
   - **Type:** `Email (SMTP)`
   - **SMTP Server:** `smtp.gmail.com` (or your SMTP server)
   - **SMTP Port:** `587` (STARTTLS) or `465` (SSL/TLS)
   - **Username:** Your email address
   - **Password:** App password (for Gmail) or your email password
   - **From Email:** Your email address
   - **To Email:** Destination email address (can be the same)
   - **Use TLS/STARTTLS:** Checked (for ports 587/465)
   - **Enabled:** Checked (default)
4. Click **"Test"** - you should receive a test email
5. Click **"Save"**

### Example Configuration (Gmail)

```json
{
  "name": "Email Alerts",
  "type": "smtp",
  "config": {
    "smtp_host": "smtp.gmail.com",
    "smtp_port": 587,
    "smtp_user": "your-email@gmail.com",
    "smtp_password": "abcd efgh ijkl mnop",
    "from_email": "your-email@gmail.com",
    "to_email": "alerts@example.com",
    "use_tls": true
  },
  "enabled": true
}
```

### Common SMTP Servers

| Provider | SMTP Server | Port | TLS |
|----------|-------------|------|-----|
| **Gmail** | `smtp.gmail.com` | 587 or 465 | ✓ |
| **Outlook/Hotmail** | `smtp-mail.outlook.com` | 587 | ✓ |
| **Yahoo** | `smtp.mail.yahoo.com` | 587 or 465 | ✓ |
| **iCloud** | `smtp.mail.me.com` | 587 | ✓ |
| **Office 365** | `smtp.office365.com` | 587 | ✓ |
| **SendGrid** | `smtp.sendgrid.net` | 587 | ✓ |
| **Mailgun** | `smtp.mailgun.org` | 587 | ✓ |

### Custom SMTP Server

For self-hosted or corporate SMTP servers:

1. Contact your IT department for:
   - SMTP server hostname
   - Port number (usually 25, 587, or 465)
   - Authentication credentials
   - TLS requirements
2. Enter these details in DockMon SMTP configuration
3. Test to verify

### Email Format

DockMon sends **multipart emails** with:
- **Plain text version** - For email clients that don't support HTML
- **HTML version** - Styled with dark theme for readability

### Troubleshooting SMTP

**Authentication Failed:**
- For Gmail: Use App Password, not regular password
- Verify username is the full email address
- Check password is entered correctly (no spaces)

**Connection Errors:**
- Verify SMTP server hostname is correct
- Check port number (587 for STARTTLS, 465 for SSL/TLS, 25 for unencrypted)
- Verify firewall allows outbound SMTP connections
- For self-hosted: Check server is accessible from DockMon container

**TLS Errors:**
- Port 587: Enable "Use TLS/STARTTLS"
- Port 465: Enable "Use TLS/STARTTLS"
- Port 25: Disable "Use TLS/STARTTLS" (unencrypted - not recommended)

**Missing Dependency:**
If you see "SMTP support requires 'aiosmtplib' package":
```bash
# Install in DockMon container
docker exec -it dockmon pip install aiosmtplib
```

Or rebuild DockMon with the dependency included.

---

## ntfy Setup

ntfy is a simple HTTP-based pub-sub notification service. You can use the free public server at [ntfy.sh](https://ntfy.sh) or self-host your own instance.

### Option A: Using ntfy.sh (Free Public Server)

1. **Choose a topic name** - This is your notification channel (e.g., `dockmon-alerts-abc123`)
   - Use a unique, hard-to-guess name for privacy
   - Anyone with the topic name can subscribe
2. **Subscribe on your device:**
   - **Web:** Go to `https://ntfy.sh/your-topic-name`
   - **Android:** [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) or [F-Droid](https://f-droid.org/packages/io.heckel.ntfy/)
   - **iOS:** [App Store](https://apps.apple.com/app/ntfy/id1625396347)
3. **No account required** - Just subscribe to your topic

### Option B: Self-Hosted ntfy Server

**Using Docker:**

```bash
docker run -d \
  --name ntfy \
  -p 8080:80 \
  -v /path/to/ntfy/cache:/var/cache/ntfy \
  -v /path/to/ntfy/etc:/etc/ntfy \
  binwiederhier/ntfy serve
```

**Using Docker Compose:**

```yaml
version: "3"
services:
  ntfy:
    image: binwiederhier/ntfy
    command: serve
    ports:
      - "8080:80"
    volumes:
      - /path/to/ntfy/cache:/var/cache/ntfy
      - /path/to/ntfy/etc:/etc/ntfy
    restart: unless-stopped
```

Access your server at `http://your-server-ip:8080`

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `ntfy Alerts` (or your preference)
   - **Type:** `ntfy`
   - **Server URL:** `https://ntfy.sh` (or your self-hosted URL)
   - **Topic:** Your topic name (e.g., `dockmon-alerts-abc123`)
   - **Access Token:** (Optional) Bearer token for authenticated servers
   - **Username/Password:** (Optional) For basic auth on private servers
   - **Enabled:** Checked (default)
4. Click **"Test"** - you should receive a notification
5. Click **"Save"**

### Example Configuration

**Public ntfy.sh:**
```json
{
  "name": "ntfy Alerts",
  "type": "ntfy",
  "config": {
    "server_url": "https://ntfy.sh",
    "topic": "dockmon-alerts-abc123"
  },
  "enabled": true
}
```

**Self-hosted with authentication:**
```json
{
  "name": "ntfy Self-Hosted",
  "type": "ntfy",
  "config": {
    "server_url": "https://ntfy.example.com",
    "topic": "dockmon",
    "access_token": "tk_your_access_token_here"
  },
  "enabled": true
}
```

**Self-hosted with basic auth:**
```json
{
  "name": "ntfy Private",
  "type": "ntfy",
  "config": {
    "server_url": "https://ntfy.example.com",
    "topic": "dockmon",
    "username": "admin",
    "password": "your-password"
  },
  "enabled": true
}
```

### Priority Levels

ntfy notifications include automatic priority based on event severity:
- **Priority 5 (Urgent):** Critical events - container crashes, OOM kills
- **Priority 3 (Default):** Normal alerts - state changes, warnings

### Mobile Apps

- **Android:** [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [F-Droid](https://f-droid.org/packages/io.heckel.ntfy/)
- **iOS:** [App Store](https://apps.apple.com/app/ntfy/id1625396347)

Configure the app to connect to your server URL (or use default ntfy.sh).

---

## Webhook Setup

Webhooks allow DockMon to send alerts to any custom HTTP endpoint, enabling integration with virtually any service or automation platform.

### Use Cases

- **Custom dashboards** - Send alerts to your own monitoring system
- **Automation platforms** - Trigger n8n, Make, Zapier, or similar workflows
- **Internal APIs** - Connect to internal notification or ticketing systems
- **Logging services** - Forward alerts to centralized logging
- **Home automation** - Trigger Home Assistant, Node-RED, or other automations

### Add to DockMon

1. In DockMon, navigate to **Settings** → **Notification Channels**
2. Click **"Add Channel"**
3. Enter:
   - **Name:** `Custom Webhook` (or your preference)
   - **Type:** `Webhook`
   - **URL:** Your webhook endpoint URL (must start with `http://` or `https://`)
   - **Method:** `POST` (default) or `PUT`
   - **Headers:** (Optional) Custom HTTP headers as JSON
   - **Payload Format:** `json` (default) or `form`
   - **Enabled:** Checked (default)
4. Click **"Test"** - your endpoint should receive a test payload
5. Click **"Save"**

### Example Configurations

**Basic JSON Webhook:**
```json
{
  "name": "Custom Webhook",
  "type": "webhook",
  "config": {
    "url": "https://my-service.com/alerts"
  },
  "enabled": true
}
```

**With Authentication Header:**
```json
{
  "name": "Authenticated Webhook",
  "type": "webhook",
  "config": {
    "url": "https://api.example.com/dockmon-alerts",
    "method": "POST",
    "headers": {
      "Authorization": "Bearer your-api-token",
      "X-Source": "DockMon"
    },
    "payload_format": "json"
  },
  "enabled": true
}
```

**Form-Encoded Payload:**
```json
{
  "name": "Form Webhook",
  "type": "webhook",
  "config": {
    "url": "https://legacy-system.example.com/webhook",
    "method": "POST",
    "payload_format": "form"
  },
  "enabled": true
}
```

### Webhook Payload Format

DockMon sends the following JSON payload to your webhook:

```json
{
  "title": "DockMon Alert",
  "message": "Container nginx stopped unexpectedly...",
  "timestamp": "2025-01-08T14:23:45.000000Z",
  "container": "nginx-proxy",
  "host": "Production Server",
  "action_url": "https://dockmon.example.com/quick-action?token=..."
}
```

| Field | Description |
|-------|-------------|
| `title` | Alert title |
| `message` | Full formatted alert message |
| `timestamp` | ISO 8601 timestamp (UTC) |
| `container` | Container name (if applicable) |
| `host` | Host name (if applicable) |
| `action_url` | One-click action URL (for update alerts) |

### Integration Examples

**n8n / Make / Zapier:**
1. Create a webhook trigger in your automation platform
2. Copy the webhook URL
3. Add as a DockMon webhook channel
4. Build your automation workflow based on the payload fields

**Home Assistant:**
```yaml
# configuration.yaml
automation:
  - alias: "DockMon Container Alert"
    trigger:
      - platform: webhook
        webhook_id: dockmon-alerts
    action:
      - service: notify.mobile_app
        data:
          message: "{{ trigger.json.message }}"
          title: "{{ trigger.json.title }}"
```

**Node-RED:**
1. Add an HTTP In node (POST method)
2. Set the URL path (e.g., `/dockmon-webhook`)
3. Connect to your notification or processing nodes
4. Use the full Node-RED URL as your DockMon webhook

### Troubleshooting Webhooks

**No request received:**
- Verify URL is accessible from DockMon container
- Check firewall allows outbound connections
- For local services, use container-accessible addresses (not `localhost`)

**Authentication errors:**
- Verify `Authorization` header format matches your service requirements
- Check for typos in API tokens

**Wrong payload format:**
- Some services require `form` instead of `json` - try switching
- Check if your endpoint expects specific Content-Type headers

---

## Custom Alert Templates

DockMon v2 provides powerful template customization for alert notifications with multiple template levels and extensive variable substitution.

### Template Priority

Templates are selected in the following priority order:

1. **Custom Rule Template** - Template defined on individual alert rules (highest priority)
2. **Category Template** - Alert category-specific templates (metric, state change, health, update)
3. **Global Default Template** - System-wide default template
4. **Built-in Fallback** - Hard-coded templates by alert kind (lowest priority)

### Available Variables

All templates support these variables with automatic substitution:

| Variable | Description | Example |
|----------|-------------|---------|
| **Container/Host Info** | | |
| `{CONTAINER_NAME}` | Container name | `nginx-proxy` |
| `{CONTAINER_ID}` | Short container ID (12 chars) | `a1b2c3d4e5f6` |
| `{HOST_NAME}` | Docker host name | `Production Server` |
| `{HOST_ID}` | Host identifier | `7be442c9-24bc-4047-b33a-41bbf51ea2f9` |
| `{IMAGE}` | Docker image name | `nginx:latest` |
| **Alert Context** | | |
| `{SEVERITY}` | Alert severity level | `CRITICAL`, `WARNING`, `INFO` |
| `{KIND}` | Alert kind/type | `container_stopped`, `cpu_high` |
| `{TITLE}` | Alert title | `Container Stopped - nginx-proxy` |
| `{MESSAGE}` | Alert message | `Container exited unexpectedly` |
| `{STATE}` | Alert state | `firing`, `resolved` |
| `{RULE_NAME}` | Alert rule that triggered | `Critical Containers` |
| `{RULE_ID}` | Alert rule ID | `rule_456` |
| **State Changes** | | |
| `{OLD_STATE}` | Previous container state | `running` |
| `{NEW_STATE}` | Current container state | `exited` |
| `{EXIT_CODE}` | Container exit code (formatted) | `137 (SIGKILL - Force killed / OOM)` |
| `{EVENT_TYPE}` | Docker event type | `container_die` |
| **Timestamps** | | |
| `{TIMESTAMP}` | Full timestamp (local timezone) | `2025-09-29 14:23:45` |
| `{TIME}` | Time only | `14:23:45` |
| `{DATE}` | Date only | `2025-09-29` |
| `{FIRST_SEEN}` | When alert first occurred | `2025-09-29 14:20:00` |
| `{LAST_SEEN}` | Most recent occurrence | `2025-09-29 14:23:45` |
| **Metrics** | | |
| `{CURRENT_VALUE}` | Current metric value | `85.5` (for CPU %), `450MB` (for memory) |
| `{THRESHOLD}` | Configured threshold | `80` (for 80% threshold) |
| **Container Updates** | | |
| `{UPDATE_STATUS}` | Update status | `Available`, `Succeeded`, `Failed` |
| `{CURRENT_IMAGE}` | Current image tag | `nginx:1.24` |
| `{LATEST_IMAGE}` | Latest available image | `nginx:1.25` |
| `{CURRENT_DIGEST}` | Current image digest | `sha256:abc123...` |
| `{LATEST_DIGEST}` | Latest image digest | `sha256:def456...` |
| `{PREVIOUS_IMAGE}` | Previous image (for updates) | `nginx:1.23` |
| `{NEW_IMAGE}` | New image (for updates) | `nginx:1.24` |
| `{ERROR_MESSAGE}` | Error message (conditional) | `Pull failed: timeout` |
| **Health Checks** | | |
| `{HEALTH_CHECK_URL}` | Health check endpoint (conditional) | `http://localhost:8080/health` |
| `{CONSECUTIVE_FAILURES}` | Failure count (conditional) | `3/5 consecutive` |
| `{FAILURE_THRESHOLD}` | Max failures allowed | `5` |
| `{RESPONSE_TIME}` | Response time (conditional) | `1250ms` |
| **Other** | | |
| `{LABELS}` | Container labels | `env=prod, tier=frontend` |
| `{SCOPE_TYPE}` | Alert scope | `Container`, `Host`, `Service` |
| `{TRIGGERED_BY}` | Trigger source | `state_monitor`, `metric_monitor` |

**Note:** Conditional variables like `{ERROR_MESSAGE}`, `{HEALTH_CHECK_URL}`, etc. only appear when relevant data exists. Otherwise, they are removed from the final message.

### Default Templates by Category

DockMon v2 includes specialized templates for different alert types:

**State Change Alerts:**
```markdown
🚨 **{SEVERITY} Alert: {KIND}**

**Container:** {CONTAINER_NAME}
**Host:** {HOST_NAME}
**State change:** {OLD_STATE} to {NEW_STATE}
**Exit code:** {EXIT_CODE}
**Time:** {TIMESTAMP}
**Rule:** {RULE_NAME}
```

**Metric Alerts (CPU, Memory, Disk):**
```markdown
🚨 **{SEVERITY} Alert: {KIND}**

**Container:** {CONTAINER_NAME}
**Host:** {HOST_NAME}
**Current Value:** {CURRENT_VALUE} (threshold: {THRESHOLD})
**Time:** {TIMESTAMP}
**Rule:** {RULE_NAME}
```

**Health Check Alerts:**
```markdown
🏥 **{SEVERITY} Alert: Health Check Failed**

**Container:** {CONTAINER_NAME}
**Host:** {HOST_NAME}
**Status:** {OLD_STATE} → {NEW_STATE}
{HEALTH_CHECK_URL}{ERROR_MESSAGE}{CONSECUTIVE_FAILURES}{RESPONSE_TIME}
**Time:** {TIMESTAMP}
**Rule:** {RULE_NAME}
```

**Update Alerts:**
```markdown
🔄 **Container Update - {UPDATE_STATUS}**

**Container:** `{CONTAINER_NAME}`
**Host:** {HOST_NAME}
**Current:** {CURRENT_IMAGE}
**Latest:** {LATEST_IMAGE}
**Digest:** {LATEST_DIGEST}
**Time:** {TIMESTAMP}
**Update Status:** {UPDATE_STATUS}
**Rule:** {RULE_NAME}
```

### Example Templates

**Simple:**
```
Alert: {CONTAINER_NAME} on {HOST_NAME} changed from {OLD_STATE} to {NEW_STATE}
```

**Detailed:**
```
Container Alert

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

### Customizing Templates

**Global Default Template:**
1. Navigate to **Settings** → **Alert & Notifications**
2. Scroll to **Default Alert Template** section
3. Edit the template using variables above
4. Click **"Save"**

**Category-Specific Templates:**
1. Navigate to **Settings** → **Alert & Notifications**
2. Find the category template section (Metric, State Change, Health, Update)
3. Edit the template for that category
4. Click **"Save"**

**Per-Rule Custom Templates:**
1. Navigate to **Settings** → **Alert Rules**
2. Edit an existing rule or create a new one
3. Expand the **Advanced Options** section
4. Enter a custom template in the **Custom Template** field
5. Click **"Save Rule"**

Templates support Markdown formatting for bold (`**text**`), code blocks (`` `text` ``), and line breaks.

---

## Testing Notifications

### Test a Channel

1. Navigate to **Settings** → **Notification Channels**
2. Find the channel you want to test in the list
3. Click the **"Test"** button (icon button to the right of the channel)
4. You should receive a test notification within seconds

### Test Message Content

Test messages include:
- DockMon branding
- "This is a test notification" message
- Current timestamp
- Channel configuration confirmation

### Troubleshooting Tests

**No notification received?**
- Verify webhook URL / credentials are correct
- Check channel is **Enabled**
- For Discord: Verify channel permissions
- For Telegram: Verify bot is in the chat
- For Pushover: Verify app is installed and logged in
- For Gotify: Verify server URL is accessible and token is correct
- For SMTP: Verify credentials and check spam/junk folder

**Error messages:**
- `401 Unauthorized` - Invalid credentials
- `404 Not Found` - Webhook URL is incorrect
- `429 Too Many Requests` - Rate limited, wait and try again
- `Network error` - Check internet connection

---

## Managing Notification Channels

### Edit a Channel

1. Navigate to **Settings** → **Notification Channels**
2. Click the **Edit** icon (pencil) next to the channel
3. Modify any configuration fields
4. Optionally click **"Test"** to verify changes
5. Click **"Save"**

### Enable/Disable a Channel

**Quick Toggle:**
1. Navigate to **Settings** → **Notification Channels**
2. Click the **Power** icon next to the channel
3. Channel is immediately enabled/disabled
4. Disabled channels won't send notifications but remain configured

**Via Edit:**
1. Click the **Edit** icon on the channel
2. Toggle the **"Enabled"** checkbox
3. Click **"Save"**

### Delete a Channel

⚠️ **Warning:** Deleting a channel affects linked alert rules.

1. Navigate to **Settings** → **Notification Channels**
2. Click the **Delete** icon (trash) next to the channel
3. Review the deletion confirmation dialog showing:
   - Which alert rules use this channel
   - Whether any rules will be deleted (if they only use this channel)
4. Confirm deletion

**What happens:**
- Channel is permanently deleted
- Alert rules using ONLY this channel may be affected (warned before deletion)
- Alert rules with multiple channels have this channel removed but remain active
- You can re-create the channel later if needed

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
- [Settings](Settings) - Advanced notification settings