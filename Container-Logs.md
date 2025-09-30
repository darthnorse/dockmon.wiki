# Container Logs

The Container Logs viewer provides real-time access to container logs with support for viewing multiple containers simultaneously. This powerful tool is designed for debugging, monitoring, and troubleshooting containerized applications.

## Overview

Access container logs in two ways:
1. **Container Logs Page** - Multi-container viewer (desktop/tablet only)
2. **Container Modal** - Single container view via the Logs tab (all devices)

## Container Logs Page

Navigate to **Container Logs** in the sidebar under the "Audit" section.

### Features

#### Multi-Container Selection
- Select up to **15 containers simultaneously** from any host
- Containers are grouped by host in the dropdown
- Checkbox-based selection with visual feedback
- Color-coded container names for easy identification

**Note**: The 15-container limit ensures optimal performance and prevents API overload.

#### Real-Time Updates
- Logs auto-refresh every 2 seconds by default
- Toggle auto-refresh on/off with the checkbox
- Manual refresh by changing selections or filters

#### Filtering & Search
- **Search** - Filter logs by text content in real-time
- **Lines** - Choose how many lines to display (50, 100, 200, 500, 1000, or All)
- **Timestamps** - Toggle timestamp display on/off

#### Sorting Options
- **Newest First** (default) - Most recent logs at the top
- **Oldest First** - Chronological order from start

#### Export Logs
- **Download** button exports current logs to a text file
- Includes all visible logs with timestamps and container names
- Useful for sharing debugging information or archiving

#### Clear Logs
- **Clear** button removes all currently displayed logs
- Fresh start for focused troubleshooting sessions

### Multi-Container View

When multiple containers are selected:
- Each log line shows a **color-coded container name badge**
- 8 distinct colors cycle through selected containers
- Border accent matches container color for quick visual scanning
- Interleaved logs sorted by timestamp for correlation

### Color Coding

Containers are assigned colors in order of selection:
1. 🔵 Blue
2. 🟢 Green
3. 🟠 Orange
4. 🔴 Red
5. 🟣 Purple
6. 🟡 Yellow
7. 🔵 Cyan
8. 🟤 Pink

Colors repeat if more than 8 containers are selected.

### Performance Considerations

**15-Container Limit**: Selecting more than 15 containers will show a warning and prevent the 16th selection. This limit ensures:
- Reasonable API load
- Good browser performance
- Readable multi-container output
- Fast auto-refresh cycles

For viewing logs from many containers, use the single-container view via container modals instead.

## Container Modal Logs

Access individual container logs through:
1. Click any container card on the Dashboard or Hosts page
2. Select the **Logs** tab in the modal
3. View logs for that specific container

### Features
- Same filtering and search capabilities
- Line count selection (50-1000 lines)
- Timestamp toggle
- Refresh button for manual updates
- Works on all devices (desktop, tablet, mobile)

### Mobile Experience

On mobile devices:
- Container Logs page is hidden (limited screen space)
- Use container modals to view logs instead
- Tap any container → Logs tab
- Full-featured log viewer optimized for mobile

## Log Format

### With Timestamps
```
09/30/2025, 03:05:50 PM  [blueapi]  2025-09-30T21:05:50Z INFO [http server] 200 GET /api/health wrote 158 to [::1]:47980 in 47.239µs
```

### Without Timestamps
```
[blueapi]  2025-09-30T21:05:50Z INFO [http server] 200 GET /api/health wrote 158 to [::1]:47980 in 47.239µs
```

**Note**: Some containers include their own timestamps in log messages. The DockMon timestamp shows when the log was received.

## Use Cases

### Debugging Multiple Services
- Select all related containers (e.g., frontend, backend, database)
- Watch logs interleaved in real-time
- Correlate events across services
- Search for specific error messages or request IDs

### Monitoring Application Startup
- Select containers in dependency order
- Watch initialization sequence
- Identify which service is slow to start
- Verify all services connect successfully

### Troubleshooting Errors
- Search for error keywords across multiple containers
- Filter to recent logs (last 100 lines)
- Export logs for sharing with team
- Compare "before" and "after" behavior

### Performance Analysis
- Watch request logs from multiple instances
- Identify slow endpoints or queries
- Correlate database queries with API responses
- Monitor resource usage warnings

## Best Practices

### Efficient Selection
- Start with fewer containers (2-3) for focused debugging
- Add more containers as needed to expand context
- Use the 15-container limit wisely - select only relevant containers
- Deselect containers you're no longer monitoring

### Search & Filter
- Use search to focus on specific issues or request IDs
- Reduce line count (50-100) for faster loading with many containers
- Turn off timestamps if logs already include them
- Clear logs periodically during long debugging sessions

### Auto-Refresh
- Keep auto-refresh enabled for real-time monitoring
- Disable auto-refresh when reading historical logs carefully
- Re-enable after making selections or filter changes

### Export & Share
- Export logs before clearing for documentation
- Include timestamps when sharing logs with team
- Download logs for offline analysis or archiving
- Use search to reduce exported logs to relevant entries only

## Limitations

- **15 containers maximum** - Hard limit to protect performance
- **Desktop/Tablet only** - Multi-container viewer not available on mobile
- **No log persistence** - Logs are fetched from Docker in real-time, not stored
- **Pagination not available** - Use line count filter instead

## Tips

- **Quick Container Selection**: Click the dropdown, select containers with checkboxes, logs appear immediately
- **Color Identification**: Each container gets a unique color badge for easy scanning
- **Search While Streaming**: Search filters work in real-time even with auto-refresh enabled
- **Dynamic Window Size**: The log viewer adapts to your screen resolution (minimum 500px height)
- **Keyboard-Friendly**: Use Tab to navigate, Enter to toggle checkboxes

## Related Pages

- [Event Viewer](Event-Viewer) - System-wide event audit trail
- [Container Operations](Container-Operations) - Managing containers
- [Managing Hosts](Managing-Hosts) - Multi-host container access
- [Troubleshooting](Troubleshooting) - Common issues and solutions
