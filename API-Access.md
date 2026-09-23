# API Access

DockMon provides both a web interface and a REST API for automation and integration with external tools.

> **New in v2.1.8:** API key authentication makes it easy to integrate DockMon with automation tools, dashboards, and monitoring systems.

## Why Use the API?

- **Homepage Dashboards** - Display container status on your homepage
- **Ansible Automation** - Automate container deployments and updates
- **Monitoring Systems** - Integrate with Uptime Kuma, Prometheus, etc.
- **CI/CD Pipelines** - Deploy containers from GitHub Actions, Jenkins, etc.
- **Custom Scripts** - Build your own automation tools

---

## Authentication Methods

DockMon supports two authentication methods:

### 1. Session Cookies (Web UI)
Used automatically when you log in to the web interface. No setup required.

### 2. API Keys (Automation)
For external tools that can't use a browser session.

**This guide focuses on API keys.**

---

## Creating Your First API Key

### Step 1: Access API Key Settings

1. Log in to DockMon web interface
2. Click **Settings** in the sidebar
3. Navigate to the **API Keys** tab

### Step 2: Create API Key

1. Click **Create API Key**
2. Fill in the details:
   - **Name**: Descriptive name (e.g., "Homepage Dashboard")
   - **Description**: Optional notes about usage
   - **Permissions**: Choose the appropriate scope (see below)
   - **IP Allowlist**: Optional (leave empty for now)
   - **Expiration**: Optional (recommended for temporary keys)

3. Click **Create API Key**

### Step 3: Save Your Key

⚠️ **CRITICAL**: The API key is shown **only once**. Copy it immediately!

```
dockmon_A1b2C3d4E5f6G7h8I9j0K1L2M3N4O5P6Q7R8S9T0
```

Store it securely - you cannot retrieve it later.

---

## Permission Scopes

Choose the appropriate permission level for your use case:

| Scope | Permissions | Use Cases |
|-------|------------|-----------|
| **Read-Only** | View containers, hosts, logs | Homepage, monitoring dashboards, read-only integrations |
| **Read & Write** | View + manage containers (restart, update, etc.) | Ansible automation, CI/CD pipelines, container management scripts |
| **Full Admin** | Everything (create API keys, manage hosts, alerts, etc.) | Complete system access, backup scripts, administrative tools |

**Security Best Practice:** Use the minimum required permissions (principle of least privilege).

- Dashboard? → **Read-Only**
- Automation? → **Read & Write**
- Full access needed? → **Full Admin**

An API key belongs to exactly one group. If that group has a [host visibility](Host-Visibility) scope, the key sees only those hosts — requests for any other host return `404`, and lists are filtered the same way as for a user in that group.

---

## Using Your API Key

### Quick Test (curl)

Test your API key with a simple command:

```bash
curl https://dockmon.local:8001/api/hosts \
  -H "Authorization: Bearer YOUR_API_KEY_HERE"
```

You should see a JSON response with your Docker hosts.

### Python Example

```python
import requests

# Your API key
API_KEY = "dockmon_your_key_here"
BASE_URL = "https://dockmon.local:8001"

# Make authenticated request
headers = {"Authorization": f"Bearer {API_KEY}"}
response = requests.get(f"{BASE_URL}/api/hosts", headers=headers, verify=False)

if response.status_code == 200:
    hosts = response.json()
    print(f"Found {len(hosts)} Docker hosts")
else:
    print(f"Error: {response.status_code}")
```

### Ansible Example

```yaml
---
- name: Restart container using DockMon API
  hosts: localhost
  gather_facts: no
  vars:
    dockmon_url: "https://dockmon.local:8001"
    dockmon_api_key: "{{ lookup('env', 'DOCKMON_API_KEY') }}"
    host_id: "your-host-id"
    container_id: "your-container-id"

  tasks:
    - name: Restart container
      uri:
        url: "{{ dockmon_url }}/api/hosts/{{ host_id }}/containers/{{ container_id }}/restart"
        method: POST
        headers:
          Authorization: "Bearer {{ dockmon_api_key }}"
        validate_certs: no
      register: result

    - name: Show result
      debug:
        var: result.json
```

### Homepage Integration

Add DockMon to your [Homepage](https://gethomepage.dev/) dashboard:

```yaml
- DockMon:
    icon: docker.png
    href: https://dockmon.local:8001
    description: Docker Container Monitor
    widget:
      type: customapi
      url: https://dockmon.local:8001/api/hosts
      headers:
        Authorization: Bearer YOUR_READ_ONLY_KEY_HERE
      mappings:
        - field: length
          label: Docker Hosts
        - field: 0.containers_running
          label: Running
        - field: 0.containers_total
          label: Total Containers
```

---

## Security Best Practices

### 1. Use Appropriate Scopes

- ✅ **Read-only** keys for dashboards
- ✅ **Write** keys for automation
- ✅ **Admin** keys only when necessary

### 2. Rotate Keys Regularly

Create new keys and revoke old ones periodically (e.g., every 90 days).

### 3. Set Expiration Dates

Use expiration dates for temporary integrations or testing:

```
Expiration: 90 days
```

### 4. Secure Storage

**Never** commit API keys to version control:

```bash
# ❌ WRONG: Hard-coded in script
API_KEY = "dockmon_xxxxx"

# ✅ CORRECT: Environment variable
API_KEY = os.getenv("DOCKMON_API_KEY")
```

### 5. IP Restrictions (Advanced)

If DockMon is behind a reverse proxy, you can restrict keys to specific IP addresses:

```
Allowed IPs: 192.168.1.0/24, 10.0.0.5
```

⚠️ **Warning**: IP restrictions only work correctly when `REVERSE_PROXY_MODE=true` is set. See [Security Guide](https://github.com/darthnorse/dockmon/blob/main/docs/API_KEY_SECURITY_CAVEATS.md) for important details.

---

## API Reference

For the complete API documentation with all endpoints, request/response schemas, and interactive testing:

🔗 **[Full API Documentation](https://dockmon.local:8001/docs)**

The API docs include:
- All available endpoints
- Request/response examples
- Interactive "Try it out" feature
- Schema definitions
- Authentication requirements

### Deployment Examples

📘 **[API Deployment Examples](API-Deployment-Examples)** - Comprehensive guide with:
- Stack deployment examples (Docker Compose)
- Container deployment examples
- Real-world use cases (media servers, VPNs, etc.)
- Python and curl examples
- Error handling and troubleshooting

### Dashboard Summary Endpoint

**New in v2.1.8:** Quick summary endpoint for external dashboards and monitoring systems.

```bash
GET /api/dashboard/summary
```

**Authentication:** Requires read-only API key or higher

**Response:**
```json
{
  "hosts": {
    "online": 4,
    "total": 5,
    "offline": 1
  },
  "containers": {
    "running": 20,
    "stopped": 3,
    "paused": 1,
    "total": 24
  },
  "updates": {
    "available": 3
  },
  "timestamp": "2025-11-14T21:22:00Z"
}
```

**Features:**
- Aggregated statistics across all hosts
- 30-second cache (optimized for frequent polling)
- Perfect for Homepage, Grafana, Uptime Kuma, etc.

**Example:**
```bash
curl https://dockmon.local:8001/api/dashboard/summary \
  -H "Authorization: Bearer YOUR_READ_ONLY_KEY"
```

**Use Cases:**
- Dashboard widgets (Homepage, Homarr, Dashy)
- Monitoring systems (Prometheus, Grafana)
- Status page integrations
- Custom dashboards and scripts

See [Homepage Integration](Homepage-Integration) for detailed dashboard setup guide.

---

## Troubleshooting

### "401 Not authenticated"

**Cause**: Missing or invalid API key

**Solution**:
1. Verify key is correct (copy-paste errors are common)
2. Check key isn't expired or revoked
3. Ensure `Authorization: Bearer` prefix is included

### "403 Insufficient permissions"

**Cause**: API key lacks required scope

**Solution**:
- Check operation requirements (e.g., restart requires `write`)
- Verify key has appropriate scope in Settings → API Keys
- Create new key with higher permissions if needed

### "IP address not allowed"

**Cause**: Your IP is not in the key's allowlist

**Solution**:
1. Remove IP restrictions (if not needed)
2. Add your IP to the allowlist
3. Check `REVERSE_PROXY_MODE=true` if behind proxy

### SSL Certificate Warnings

**Cause**: DockMon uses self-signed certificates by default

**Solutions**:
- **Python**: Use `verify=False` (for testing only!)
- **curl**: Use `-k` or `--insecure` flag
- **Production**: Deploy behind reverse proxy with valid SSL cert

---

## Common Use Cases

### Container Health Monitoring

```bash
# Check if container is running
curl https://dockmon.local:8001/api/hosts/HOST_ID/containers/CONTAINER_ID \
  -H "Authorization: Bearer YOUR_KEY"
```

### Automated Container Updates

```bash
# Check for container update
curl -X POST https://dockmon.local:8001/api/hosts/HOST_ID/containers/CONTAINER_ID/check-update \
  -H "Authorization: Bearer YOUR_WRITE_KEY"

# Execute container update (pulls new image, recreates container)
curl -X POST https://dockmon.local:8001/api/hosts/HOST_ID/containers/CONTAINER_ID/execute-update \
  -H "Authorization: Bearer YOUR_WRITE_KEY"
```

### Batch Operations

```bash
# Restart multiple containers by ID
curl -X POST https://dockmon.local:8001/api/batch \
  -H "Authorization: Bearer YOUR_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "containers",
    "action": "restart",
    "ids": ["HOST_ID:CONTAINER_ID_1", "HOST_ID:CONTAINER_ID_2"]
  }'

# Supported actions: start, stop, restart, add-tags, remove-tags,
# set-auto-restart, set-auto-update, set-desired-state, check-updates
```

---

## Additional Resources

- 📘 **[Interactive API Docs](https://dockmon.local:8001/docs)** - Full endpoint reference
- 🔒 **[Security Caveats](https://github.com/darthnorse/dockmon/blob/main/docs/API_KEY_SECURITY_CAVEATS.md)** - Important security warnings
- 🧪 **[Testing Guide](https://github.com/darthnorse/dockmon/blob/main/docs/API_KEY_TESTING_GUIDE.md)** - Comprehensive testing examples
- 💬 **[GitHub Issues](https://github.com/darthnorse/dockmon/issues)** - Report bugs or request features

---

## Frequently Asked Questions

### Can I use API keys with the web UI?

No, API keys are for programmatic access only. The web UI uses session cookies.

### How many API keys can I create?

Unlimited. Create separate keys for each integration.

### Can I see my API key again after creation?

No. Keys are hashed and cannot be retrieved. If lost, create a new key.

### Do API keys expire automatically?

Only if you set an expiration date when creating the key.

### Can I temporarily disable a key?

Yes, revoke the key in Settings → API Keys. You can create a new one later.

### Is it safe to use API keys over HTTP?

No! Always use HTTPS. API keys transmitted over HTTP can be intercepted.

---

**Need help?** Check the [FAQ](FAQ) or [open an issue](https://github.com/darthnorse/dockmon/issues) on GitHub.
