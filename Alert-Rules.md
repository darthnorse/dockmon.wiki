# Alert Rules

Alert rules allow you to receive notifications when containers experience specific events or states. DockMon's flexible alerting system lets you monitor specific containers or all containers across all hosts.

---

## Overview

Alert rules consist of:
- **Target containers**: Which containers to monitor (specific or all)
- **Trigger conditions**: What events/states trigger alerts
- **Notification channels**: Where to send alerts
- **Cooldown period**: Minimum time between repeated alerts

---

## Creating Alert Rules

### From the Dashboard

1. Navigate to **Alert Rules** page (sidebar)
2. Click **Create Rule**
3. Configure the rule (see sections below)
4. Click **Create Alert Rule**

### Rule Name

Choose a descriptive name that indicates what the rule monitors:
- ✅ "Production DB Container Down"
- ✅ "Critical Services OOM"
- ✅ "All Containers Monitor"
- ❌ "Rule 1" (not descriptive)

---

## Container Selection

### Monitor Specific Containers

Select individual containers from the checkbox list. Each container shows:
- Container name
- Host name (in gray)
- Current status

**Use case:** Monitor critical services that require immediate attention.

**Example:**
```
✓ postgres (Production Server)
✓ redis (Production Server)
✓ nginx (Load Balancer)
```

### Monitor All Containers

Check **"Monitor All Containers (all hosts)"** to automatically monitor every container across all Docker hosts.

**Benefits:**
- ✅ No need to update rule when adding new containers
- ✅ Automatically monitors containers added in the future
- ✅ Works across all hosts (current and future)

**Use case:** Catch-all monitoring for any container failure.

---

## Container Renames and Orphaned Alerts

### ⚠️ Important: Container Name Changes

**Alert rules that monitor specific containers** use the exact container name. If you rename a container, the alert rule will become "orphaned" and stop working.

#### What Happens When a Container is Renamed?

1. **Alert rule becomes orphaned** - No longer matches any running containers
2. **DockMon detects this automatically** - Runs periodic checks for orphaned alerts
3. **Dashboard shows warning** - Rule displays a **⚠ BROKEN** badge
4. **Details provided** - Warning shows which container(s) are missing

**Example:**
```
⚠ BROKEN

Warning: Container(s) not found: old-container-name (Production Server)
```

#### How to Fix Orphaned Alerts

You have two options:

**Option 1: Edit the alert rule**
1. Click **Edit** on the broken alert
2. Uncheck the old container name
3. Check the new container name
4. Save the rule

**Option 2: Delete and recreate**
1. Click **Delete** on the broken alert
2. Create a new rule with the correct container name

#### Preventing Orphaned Alerts

**Best practice:** Use **"Monitor All Containers"** for rules that should apply broadly. This approach:
- ✅ **Survives container renames** - Doesn't rely on exact names
- ✅ **Auto-includes new containers** - No manual updates needed
- ✅ **Never becomes orphaned** - Always matches current containers

**Use specific container selection only when:**
- You need to monitor a small set of critical containers
- Different containers need different alert rules
- You want granular control over what triggers alerts

---

## Trigger Conditions

### Docker Events

React to **what happens** to containers. Events are one-time occurrences.

#### Critical Events

| Event | Description | When to Use |
|-------|-------------|-------------|
| **Out of Memory** | Container killed due to memory limit | Always monitor - indicates resource problems |
| **Die (non-zero exit)** | Container crashed or failed | Always monitor - indicates application errors |
| **Health: Unhealthy** | Health check failed | Monitor critical services with health checks |

#### Warning Events

| Event | Description | When to Use |
|-------|-------------|-------------|
| **Killed** | Container forcefully terminated (SIGKILL) | Monitor for unexpected terminations |
| **Die (clean exit)** | Container exited cleanly (exit code 0) | Unexpected stops of always-on services |
| **Restart Loop** | Container restarted multiple times rapidly | Indicates unstable container |
| **Stuck Removing** | Container stuck in "removing" state >2min | Rare, but indicates Docker issues |

#### Info Events

| Event | Description | When to Use |
|-------|-------------|-------------|
| **Started** | Container successfully started | Confirmation of successful restarts |
| **Stopped** | Container stopped gracefully (SIGTERM) | Track planned shutdowns |
| **Health: Healthy** | Health check passed | Confirmation after recovery |
| **Created** | New container created from image | Track deployments |

### Docker States

React to the **current status** of containers. States are persistent conditions.

#### Critical States

| State | Description | When to Use |
|-------|-------------|-------------|
| **Exited** | Container has stopped running | Always monitor - container is down |
| **Dead** | Container exited and cannot restart | Always monitor - requires intervention |

#### Warning States

| State | Description | When to Use |
|-------|-------------|-------------|
| **Paused** | Container paused and not running | Monitor if you don't pause containers manually |
| **Removing** | Container being deleted | Track container lifecycle |

#### Info States

| State | Description | When to Use |
|-------|-------------|-------------|
| **Created** | Container created but not started | Track container creation |
| **Running** | Container currently running | Confirmation alerts after issues |
| **Restarting** | Container in process of restarting | Track restart activity |

### Events vs. States

| Aspect | Events | States |
|--------|--------|--------|
| **Nature** | One-time occurrence | Persistent condition |
| **Trigger** | When something happens | When status matches |
| **Example** | Container dies | Container **is** exited |
| **Use for** | Catching problems as they occur | Monitoring current health |

**Default Selection:**
- ✅ Exited (state)
- ✅ Dead (state)

These defaults catch stopped containers regardless of how they stopped.

---

## Notification Channels

Select where to send alerts. Each rule can notify multiple channels.

### Configuring Channels

If you haven't set up notification channels yet:

1. Click **Configure Channels** in the alert rule modal
2. Or navigate to **Notifications** (sidebar)
3. Add channels (Discord, Slack, Telegram, Pushover)
4. Test each channel
5. Return to alert rule creation

See [Notifications](Notifications) for detailed setup.

### Multi-Channel Alerts

Example configuration:
```
✓ Discord: #monitoring
✓ Telegram: @ops_team
✓ Pushover: Mobile Alerts
```

All three channels receive the same alert.

---

## Cooldown Period

Prevents notification spam by setting minimum time between alerts for the same container.

**Default:** 15 minutes

**Example:**
- Container crashes at 10:00 AM → Alert sent
- Container crashes again at 10:05 AM → Alert suppressed (within cooldown)
- Container crashes again at 10:20 AM → Alert sent (cooldown expired)

**Recommended values:**
- **5 minutes**: Rapidly changing environments, need immediate feedback
- **15 minutes**: Most production environments (default)
- **60 minutes**: Stable environments, reduce noise

**Note:** Cooldown applies per-container, not per-rule. Different containers can trigger alerts independently.

---

## Alert Rule Examples

### Example 1: Critical Production Monitoring

```
Name: Production Critical Services
Containers: postgres, redis, nginx (Production Server)
Events: Out of Memory, Die (non-zero exit), Health: Unhealthy
States: Exited, Dead
Channels: Discord #critical, Pushover Mobile, Telegram @oncall
Cooldown: 5 minutes
```

**Rationale:** Immediate alerts for critical services with minimal cooldown.

### Example 2: Catch-All Monitoring

```
Name: All Containers Monitor
Containers: ✓ Monitor All Containers (all hosts)
Events: Out of Memory, Die (non-zero exit)
States: Exited, Dead
Channels: Discord #monitoring
Cooldown: 15 minutes
```

**Rationale:** Broad monitoring for any container failure. Survives container renames.

### Example 3: Development Environment

```
Name: Dev Container Stops
Containers: ✓ Monitor All Containers (all hosts)
Events: Die (clean exit), Die (non-zero exit)
States: Exited
Channels: Slack #dev-alerts
Cooldown: 30 minutes
```

**Rationale:** Lower urgency, longer cooldown for non-production.

### Example 4: Health Check Monitoring

```
Name: Service Health Monitoring
Containers: api-backend, frontend (Production Server)
Events: Health: Unhealthy
States: (none)
Channels: Discord #health-checks, Telegram @devops
Cooldown: 10 minutes
```

**Rationale:** Only monitor health check failures, not full container stops.

---

## Managing Alert Rules

### Viewing Rules

The Alert Rules page shows:
- Rule name
- Target containers (count or "All containers")
- Trigger conditions summary
- Notification channels (badges)
- Enabled/disabled status
- **⚠ BROKEN badge** (if orphaned)

### Editing Rules

1. Click **Edit** (pencil icon)
2. Modify any settings
3. Click **Update Alert Rule**

**Note:** Editing resets the cooldown timer for all containers in the rule.

### Disabling Rules

Toggle the **Enabled** switch to temporarily disable alerts without deleting the rule.

**Use cases:**
- Planned maintenance
- Temporary development work
- Testing configuration changes

### Deleting Rules

1. Click **Delete** (trash icon)
2. Confirm deletion

**Warning:** This action cannot be undone. Consider disabling instead.

---

## Blackout Windows

Suppress alerts during scheduled maintenance or quiet hours.

See [Blackout Windows](Blackout-Windows) for details.

---

## Testing Alert Rules

### Testing Notification Delivery

1. Configure notification channel
2. Use **Test** button on channel
3. Verify message received

### Testing Alert Rule Triggers

To test an alert rule without actually breaking containers:

1. Create a test container that exits immediately:
```bash
docker run --name test-alert alpine sh -c "exit 1"
```

2. Verify alert triggered (check notification channel)

3. Clean up:
```bash
docker rm test-alert
```

**Note:** Respect cooldown periods when testing. Wait for cooldown to expire between tests.

---

## Best Practices

### ✅ Do's

- **Use descriptive rule names** - "Production DB Down" not "Rule 1"
- **Monitor critical services specifically** - Different rules for different priorities
- **Use "All Containers" for broad monitoring** - Catch everything, never orphaned
- **Set appropriate cooldowns** - Balance responsiveness vs. noise
- **Test notification channels** - Before relying on them in production
- **Use multiple channels for critical alerts** - Redundancy for important services
- **Fix orphaned alerts promptly** - Check for ⚠ BROKEN badges regularly

### ❌ Don'ts

- **Don't set cooldown too low** - Causes alert fatigue (<5 minutes)
- **Don't create duplicate rules** - Consolidate similar monitoring
- **Don't ignore orphaned alerts** - Fix or delete broken rules
- **Don't forget to enable rules** - Rules are enabled by default, but check after editing
- **Don't rely solely on state monitoring** - Combine with events for faster detection

---

## Troubleshooting

### Alerts Not Triggering

**Check:**
1. ✅ Rule is **enabled** (toggle switch)
2. ✅ Container matches rule selection
3. ✅ Event/state is checked in rule configuration
4. ✅ Not within **cooldown period** (check last triggered time)
5. ✅ Not within **blackout window** (check Settings)
6. ✅ Notification channels are **configured and tested**
7. ✅ Rule is **not orphaned** (no ⚠ BROKEN badge)

### Too Many Alerts

**Solutions:**
1. Increase **cooldown period** (e.g., 15min → 30min)
2. Remove noisy containers from rule
3. Use more specific event/state triggers
4. Add **blackout window** for known noisy periods
5. Disable non-critical rules temporarily

### Orphaned Alerts After Container Rename

**This is expected behavior.** See [Container Renames and Orphaned Alerts](#container-renames-and-orphaned-alerts) above.

**Solutions:**
- Edit the rule and update container selection
- Delete and recreate the rule
- Use "Monitor All Containers" to prevent future orphaning

### Alert Fired but No Notification

**Check:**
1. Notification channel **test** succeeds
2. Channel is **selected** in alert rule
3. Check channel configuration (webhook URL, bot token, etc.)
4. Check DockMon logs for errors:
```bash
docker logs dockmon | grep -i notification
```

### Alert Rule Shows ⚠ BROKEN

**Meaning:** One or more containers in the rule no longer exist (renamed or deleted).

**Check warning details** to see which containers are missing.

**Fix:**
1. Edit rule → Remove old containers → Add new containers → Save
2. Or delete the broken rule and create a new one
3. Or switch to "Monitor All Containers" to prevent future issues

---

## Advanced: Alert Rule Matching Logic

### How DockMon Matches Containers

**For specific container selection:**
```
Match if: (host_id == rule.host_id) AND (container_name == rule.container_name)
```

This means:
- Exact string match on container name
- Must be on the correct host
- **Breaks if container is renamed** (orphaned alert)

**For "Monitor All Containers":**
```
Match if: container exists
```

This means:
- Matches all containers on all hosts
- **Survives renames** - dynamically matches current containers
- **Auto-includes new containers** - no updates needed

### Event vs. State Matching

**Events:**
- Triggered by Docker events (real-time)
- One-time occurrence
- Cooldown applies after event fires

**States:**
- Checked periodically (polling interval)
- Persistent condition
- Cooldown applies after state detected

---

## Related Documentation

- [Notifications](Notifications) - Setting up notification channels
- [Blackout Windows](Blackout-Windows) - Scheduled quiet hours
- [Settings](Settings) - Global cooldown and polling configuration
- [FAQ](FAQ#notifications--alerts) - Common questions

---

## Need Help?

- 📖 [Troubleshooting Guide](Troubleshooting)
- 💬 [GitHub Discussions](https://github.com/darthnorse/dockmon/discussions)
- 🐛 [Report an Issue](https://github.com/darthnorse/dockmon/issues)