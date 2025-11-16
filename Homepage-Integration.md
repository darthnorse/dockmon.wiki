# Homepage Integration

Display DockMon statistics on your [Homepage](https://gethomepage.dev/) dashboard using the dashboard summary API.

> **Supported Homepage Version:** v0.8.0+

---

## Quick Start

### 1. Create Read-Only API Key

1. Log in to DockMon web interface
2. Go to **Settings** → **API Keys**
3. Click **Create API Key**
4. Configure:
   - **Name**: `Homepage Dashboard`
   - **Permissions**: **Read-Only** (sufficient for dashboard display)
   - **Expiration**: 90 days (recommended)
5. Copy the API key immediately (shown only once)

### 2. Add DockMon to Homepage

DockMon uses Homepage's **Custom API** widget type, which lets you display data from any JSON API.

Edit your Homepage `services.yaml`:

```yaml
- Infrastructure:
    - DockMon:
        icon: docker.png
        href: https://dockmon.local:8001
        description: Docker Container Monitor
        widget:
          type: customapi
          url: https://dockmon.local:8001/api/dashboard/summary
          headers:
            Authorization: Bearer YOUR_READ_ONLY_API_KEY_HERE
          mappings:
            - field: hosts_summary
              label: Hosts
            - field: containers_summary
              label: Containers
            - field: updates_available
              label: Updates
            - field: alerts_active
              label: Alerts
```

> **Note:** Homepage's `customapi` widget type works with any JSON API. Learn more in [Homepage's Custom API documentation](https://gethomepage.dev/latest/widgets/services/customapi/).

### 3. Restart Homepage

```bash
docker restart homepage
```

You should now see DockMon stats on your dashboard!

---

## Display Options

### All Stats (Default - 4 fields max)

Shows all available stats using Homepage's 4-field limit:

```yaml
mappings:
  - field: hosts_summary
    label: Hosts
  - field: containers_summary
    label: Containers
  - field: updates_available
    label: Updates
  - field: alerts_active
    label: Alerts
```

**Output:**
```
Hosts:       2/2
Containers:  20/24
Updates:     3
Alerts:      1
```

### Compact View (3 fields)

If you don't need alerts, use only 3 fields:

```yaml
mappings:
  - field: hosts_summary
    label: Hosts
  - field: containers_summary
    label: Containers
  - field: updates_available
    label: Updates
```

**Output:**
```
Hosts:       2/2
Containers:  20/24
Updates:     3
```

### Individual Stats (Alternative)

Pick specific stats instead of summaries:

```yaml
mappings:
  - field: updates_available
    label: Updates
  - field: alerts_active
    label: Alerts
```

**Output:**
```
Updates: 3
Alerts:  1
```

**Available flattened fields:**
- `hosts_summary` - "2/2" format
- `containers_summary` - "20/24" format
- `updates_available` - Number (e.g., 3)
- `alerts_active` - Number (e.g., 1)

**Note:** Homepage's customapi widget works best with simple, flattened fields. The API also provides nested data (`hosts.online`, `containers.running`, etc.) but compatibility with Homepage may vary depending on your version.

---

## Security Considerations

### Use Read-Only Keys

Dashboard widgets only need **read-only** access. Never use admin keys for dashboards.

```yaml
# ✅ CORRECT: Read-only key
Authorization: Bearer dockmon_abc123_readonly

# ❌ WRONG: Admin key (unnecessary privileges)
Authorization: Bearer dockmon_xyz789_admin
```

### Set Expiration Dates

Rotate dashboard keys periodically for security:

```
Expiration: 90 days
```

When the key expires, create a new one and update your `services.yaml`.

### IP Restrictions (Advanced)

If Homepage runs on a fixed IP, you can restrict the API key:

```
Allowed IPs: 192.168.1.100
```

⚠️ **Note**: Only works when DockMon is configured with `REVERSE_PROXY_MODE=true`.

### HTTPS & Self-Signed Certificates

If DockMon uses self-signed certificates, Homepage may need additional configuration:

```yaml
widget:
  type: customapi
  url: https://dockmon.local:8001/api/dashboard/summary
  allowInsecure: true  # Allow self-signed certs
  headers:
    Authorization: Bearer YOUR_API_KEY
```

**Production Recommendation:** Use a reverse proxy with valid SSL certificates.

---

## Troubleshooting

### Widget Shows "Error"

**Possible Causes:**
1. Invalid API key
2. DockMon is unreachable from Homepage container
3. SSL certificate issues

**Debug Steps:**

1. **Test API key manually:**
   ```bash
   curl https://dockmon.local:8001/api/dashboard/summary \
     -H "Authorization: Bearer YOUR_API_KEY"
   ```

2. **Check Homepage can reach DockMon:**
   ```bash
   docker exec homepage curl https://dockmon.local:8001/api/dashboard/summary -k
   ```

3. **Check Homepage logs:**
   ```bash
   docker logs homepage
   ```

### Widget Shows No Data

**Cause:** Incorrect field mappings

**Solution:** Verify field names match the API response:

```json
{
  "hosts": { "online": 2, "total": 2, "offline": 0 },
  "containers": { "running": 20, "stopped": 3, "paused": 1, "total": 24 },
  "updates": { "available": 3 },
  "alerts": { "active": 1 },
  "hosts_summary": "2/2",
  "containers_summary": "20/24",
  "updates_available": 3,
  "alerts_active": 1,
  "timestamp": "2025-11-15T19:54:52Z"
}
```

**Flattened fields (guaranteed to work with Homepage):**
- `hosts_summary` - Displays as "2/2"
- `containers_summary` - Displays as "20/24"
- `updates_available` - Number of updates (e.g., 3)
- `alerts_active` - Active alerts count (e.g., 1)

**Note:** The API also provides nested data (`hosts: {online, total, offline}`, `containers: {running, stopped, paused, total}`, etc.) which may work with other dashboard tools like Grafana or custom integrations. Use the flattened fields above for best Homepage compatibility.

### Widget Shows Stale Data

**Cause:** Homepage is caching the response

**Solution:** DockMon caches responses for 30 seconds (normal behavior). Homepage may add additional caching.

To force refresh:
1. Restart Homepage container
2. Clear browser cache
3. Wait 30 seconds for DockMon cache to expire

---

## Advanced Configurations

### Multiple DockMon Instances

If you run multiple DockMon instances (e.g., production and staging):

```yaml
- Infrastructure:
    - DockMon Production:
        icon: docker.png
        href: https://dockmon-prod.local:8001
        widget:
          type: customapi
          url: https://dockmon-prod.local:8001/api/dashboard/summary
          headers:
            Authorization: Bearer PROD_API_KEY
          mappings:
            - field: containers.running
              label: Prod Containers

    - DockMon Staging:
        icon: docker.png
        href: https://dockmon-staging.local:8001
        widget:
          type: customapi
          url: https://dockmon-staging.local:8001/api/dashboard/summary
          headers:
            Authorization: Bearer STAGING_API_KEY
          mappings:
            - field: containers.running
              label: Staging Containers
```

### Custom Icons

Homepage supports custom icons. You can use:

```yaml
icon: docker.png          # Built-in Docker icon
icon: mdi-docker          # Material Design icon
icon: /icons/dockmon.png  # Custom icon in Homepage's icons directory
```

---

## Other Dashboard Tools

The `/api/dashboard/summary` endpoint is generic and works with other dashboard tools:

### Homarr

```yaml
- name: DockMon
  icon: docker.png
  url: https://dockmon.local:8001
  widget:
    type: iframe
    src: https://dockmon.local:8001
```

### Dashy

```yaml
- title: DockMon
  icon: favicon
  url: https://dockmon.local:8001
  statusCheck: true
  statusCheckUrl: https://dockmon.local:8001/api/dashboard/summary
  statusCheckHeaders:
    Authorization: Bearer YOUR_API_KEY
```

### Grafana

Use the JSON API data source to visualize DockMon metrics:

1. Add JSON API data source
2. URL: `https://dockmon.local:8001/api/dashboard/summary`
3. Headers: `Authorization: Bearer YOUR_API_KEY`
4. Parse JSON fields: `hosts.online`, `containers.running`, etc.

### Custom Dashboards

The endpoint returns standard JSON, making it easy to integrate with any tool:

```javascript
fetch('https://dockmon.local:8001/api/dashboard/summary', {
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY'
  }
})
  .then(res => res.json())
  .then(data => {
    console.log(`Running: ${data.containers.running}/${data.containers.total}`);
    console.log(`Updates: ${data.updates.available}`);
  });
```

---

## Future: Custom Homepage Widget

A native DockMon widget for Homepage is planned for a future release. This would provide:

- Better visual design
- Automatic field mapping
- Real-time updates
- Click-through to specific containers

Stay tuned! Follow [DockMon on GitHub](https://github.com/darthnorse/dockmon) for updates.

---

## Additional Resources

- 📘 [API Access Guide](API-Access) - Complete API documentation
- 🔒 [Security Guide](Security-Guide) - Security best practices
- 🏠 [Homepage Documentation](https://gethomepage.dev/latest/widgets/services/customapi/) - Custom API widget reference
- 💬 [GitHub Issues](https://github.com/darthnorse/dockmon/issues) - Report bugs or request features

---

**Need help?** Check the [FAQ](FAQ) or [open an issue](https://github.com/darthnorse/dockmon/issues) on GitHub.
