# Reverse Proxy Deployment Guide

This guide covers deploying DockMon behind a reverse proxy (Traefik, Caddy, nginx Proxy Manager, etc.) for production environments.

## Table of Contents

- [Overview](#overview)
- [Configuration Options](#configuration-options)
  - [Option 1: HTTP Mode (Recommended)](#option-1-http-mode-recommended)
  - [Option 2: HTTPS Passthrough](#option-2-https-passthrough)
- [Traefik Setup](#traefik-setup)
- [Caddy Setup](#caddy-setup)
- [nginx Proxy Manager Setup](#nginx-proxy-manager-setup)
- [Subpath Deployment](#subpath-deployment)
- [Troubleshooting](#troubleshooting)

## Overview

DockMon supports two deployment modes when running behind a reverse proxy:

| Feature | HTTP Mode | HTTPS Passthrough |
|---------|-----------|-------------------|
| **Setup Complexity** | Simple | Moderate |
| **Certificate Trust** | Not required | Required |
| **Encryption** | Proxy ↔ Client only | End-to-end |
| **Use Case** | Most deployments | High-security environments |

## Configuration Options

### Option 1: HTTP Mode (Recommended)

In HTTP mode, DockMon runs HTTP on port 80, and your reverse proxy handles HTTPS termination.

**Advantages:**
- Simpler setup with no certificate trust issues
- Works with Let's Encrypt and other certificate authorities
- Standard configuration for most reverse proxies

**Security Note:** Traffic between proxy and DockMon is unencrypted but typically runs on the same Docker network (isolated from external traffic).

**Configuration:**
```yaml
services:
  dockmon:
    build:
      context: .
      dockerfile: docker/Dockerfile
    container_name: dockmon
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "8080:80"  # HTTP mode - reverse proxy handles HTTPS
    environment:
      - TZ=America/New_York
      - PYTHONPATH=/app/backend
      - PYTHONUNBUFFERED=1

      # REQUIRED: Enable reverse proxy mode (switches nginx to HTTP on port 80)
      - REVERSE_PROXY_MODE=true

      # REQUIRED: Set CORS origins to match your reverse proxy domain
      - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
    volumes:
      - dockmon_data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - traefik  # Connect to reverse proxy network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

networks:
  traefik:
    external: true

volumes:
  dockmon_data:
    driver: local
```

### Option 2: HTTPS Passthrough

In HTTPS passthrough mode, DockMon continues to serve HTTPS on port 443, and your reverse proxy forwards HTTPS traffic directly to the backend.

**Advantages:**
- End-to-end encryption (defense in depth)
- Better for high-security environments

**Disadvantages:**
- Requires reverse proxy to trust DockMon's self-signed certificate
- More complex configuration

**Configuration:**
```yaml
services:
  dockmon:
    build:
      context: .
      dockerfile: docker/Dockerfile
    container_name: dockmon
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "8443:443"  # HTTPS mode - DockMon serves HTTPS directly
    environment:
      - TZ=America/New_York
      - PYTHONPATH=/app/backend
      - PYTHONUNBUFFERED=1

      # DO NOT SET REVERSE_PROXY_MODE - keep default HTTPS mode

      # REQUIRED: Set CORS origins to match your reverse proxy domain
      - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
    volumes:
      - dockmon_data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - traefik  # Connect to reverse proxy network
    healthcheck:
      test: ["CMD", "curl", "-f", "-k", "https://localhost:443/health"]  # -k for self-signed cert
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

networks:
  traefik:
    external: true

volumes:
  dockmon_data:
    driver: local
```

---

## Traefik Setup

### HTTP Mode (Recommended)

Add these Traefik labels to your DockMon service:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.dockmon.rule=Host(`dockmon.example.com`)"
  - "traefik.http.routers.dockmon.entrypoints=websecure"
  - "traefik.http.routers.dockmon.tls=true"
  - "traefik.http.routers.dockmon.tls.certresolver=letsencrypt"
  - "traefik.http.services.dockmon.loadbalancer.server.port=80"
```

**Complete Example:**

```yaml
services:
  dockmon:
    build:
      context: .
      dockerfile: docker/Dockerfile
    container_name: dockmon
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "8080:80"
    environment:
      - TZ=America/New_York
      - PYTHONPATH=/app/backend
      - PYTHONUNBUFFERED=1
      - REVERSE_PROXY_MODE=true
      - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
    volumes:
      - dockmon_data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - traefik
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dockmon.rule=Host(`dockmon.example.com`)"
      - "traefik.http.routers.dockmon.entrypoints=websecure"
      - "traefik.http.routers.dockmon.tls=true"
      - "traefik.http.routers.dockmon.tls.certresolver=letsencrypt"
      - "traefik.http.services.dockmon.loadbalancer.server.port=80"

networks:
  traefik:
    external: true

volumes:
  dockmon_data:
    driver: local
```

### HTTPS Passthrough Mode

For HTTPS passthrough, you need to configure Traefik to trust DockMon's self-signed certificate.

**Step 1: Configure Traefik to trust self-signed certificates**

In your Traefik configuration (`traefik.yml` or `docker-compose.yml`):

```yaml
# For development/internal networks only
serversTransport:
  insecureSkipVerify: true
```

**OR** for production, extract and add the certificate to Traefik's trusted store:

```bash
# Extract DockMon's certificate
docker exec dockmon cat /etc/nginx/ssl/cert.pem > dockmon-cert.pem

# Add to Traefik configuration
serversTransport:
  rootCAs:
    - /path/to/dockmon-cert.pem
```

**Step 2: Add Traefik labels**

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.dockmon.rule=Host(`dockmon.example.com`)"
  - "traefik.http.routers.dockmon.entrypoints=websecure"
  - "traefik.http.routers.dockmon.tls=true"
  - "traefik.http.routers.dockmon.tls.certresolver=letsencrypt"
  - "traefik.http.services.dockmon.loadbalancer.server.port=443"
  - "traefik.http.services.dockmon.loadbalancer.server.scheme=https"
```

---

## Caddy Setup

### HTTP Mode (Recommended)

Create a `Caddyfile`:

```caddy
dockmon.example.com {
    reverse_proxy dockmon:80
}
```

**Complete docker-compose.yml example:**

```yaml
services:
  dockmon:
    build:
      context: .
      dockerfile: docker/Dockerfile
    container_name: dockmon
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    environment:
      - TZ=America/New_York
      - PYTHONPATH=/app/backend
      - PYTHONUNBUFFERED=1
      - REVERSE_PROXY_MODE=true
      - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
    volumes:
      - dockmon_data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - caddy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s

  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - caddy

networks:
  caddy:
    driver: bridge

volumes:
  dockmon_data:
    driver: local
  caddy_data:
    driver: local
  caddy_config:
    driver: local
```

### HTTPS Passthrough Mode

For HTTPS passthrough with Caddy, configure it to skip certificate verification:

```caddy
dockmon.example.com {
    reverse_proxy https://dockmon:443 {
        transport http {
            tls_insecure_skip_verify
        }
    }
}
```

---

## nginx Proxy Manager Setup

### HTTP Mode (Recommended)

1. **Enable reverse proxy mode** in DockMon:
   ```yaml
   environment:
     - REVERSE_PROXY_MODE=true
     - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
   ```

2. **In nginx Proxy Manager UI:**
   - **Domain Names:** `dockmon.example.com`
   - **Scheme:** `http`
   - **Forward Hostname/IP:** `dockmon` (or container IP)
   - **Forward Port:** `80`
   - **SSL:** Enable SSL with Let's Encrypt or custom certificate
   - **Websockets Support:** ✅ Enable

### HTTPS Passthrough Mode

1. **Keep HTTPS mode** in DockMon (don't set `REVERSE_PROXY_MODE`):
   ```yaml
   environment:
     - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
   ports:
     - "8443:443"
   ```

2. **In nginx Proxy Manager UI:**
   - **Domain Names:** `dockmon.example.com`
   - **Scheme:** `https`
   - **Forward Hostname/IP:** `dockmon`
   - **Forward Port:** `443`
   - **SSL:** Enable SSL with Let's Encrypt or custom certificate
   - **Websockets Support:** ✅ Enable
   - **Advanced:** Add custom nginx configuration:
     ```nginx
     proxy_ssl_verify off;
     ```

---

## Subpath Deployment

To deploy DockMon at a subpath (e.g., `https://example.com/dockmon/`), you need to set the `BASE_PATH` at both build time and runtime.

### Step 1: Set BASE_PATH in docker-compose.yml

```yaml
services:
  dockmon:
    build:
      context: .
      dockerfile: docker/Dockerfile
      args:
        - BASE_PATH=/dockmon/  # Build-time configuration
    environment:
      - BASE_PATH=/dockmon/  # Runtime configuration
      - REVERSE_PROXY_MODE=true
      - DOCKMON_CORS_ORIGINS=https://example.com
```

### Step 2: Configure Reverse Proxy

**Traefik:**
```yaml
labels:
  - "traefik.http.routers.dockmon.rule=Host(`example.com`) && PathPrefix(`/dockmon`)"
  - "traefik.http.middlewares.dockmon-strip.stripprefix.prefixes=/dockmon"
  - "traefik.http.routers.dockmon.middlewares=dockmon-strip"
```

**Caddy:**
```caddy
example.com {
    handle /dockmon/* {
        uri strip_prefix /dockmon
        reverse_proxy dockmon:80
    }
}
```

**nginx Proxy Manager:**
- **Advanced Custom Configuration:**
  ```nginx
  location /dockmon/ {
      rewrite ^/dockmon/(.*) /$1 break;
      proxy_pass http://dockmon:80;
  }
  ```

---

## Troubleshooting

### CORS Errors

**Symptom:** Browser console shows CORS errors when accessing DockMon.

**Solution:** Ensure `DOCKMON_CORS_ORIGINS` matches your reverse proxy domain exactly:
```yaml
environment:
  - DOCKMON_CORS_ORIGINS=https://dockmon.example.com
```

For multiple domains:
```yaml
environment:
  - DOCKMON_CORS_ORIGINS=https://dockmon.example.com,https://dockmon.internal.lan
```

### WebSocket Connection Failures

**Symptom:** Real-time updates don't work, browser console shows WebSocket connection errors.

**Solution:** Ensure your reverse proxy is configured for WebSocket support:

**Traefik:** Works by default

**Caddy:** Works by default

**nginx Proxy Manager:** Enable "Websockets Support" toggle in proxy host settings

**nginx:** Add these directives:
```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

### 502 Bad Gateway

**Symptom:** Reverse proxy returns 502 Bad Gateway.

**Possible causes:**
1. DockMon container is not running
2. DockMon is not on the same network as reverse proxy
3. Wrong backend port specified

**Solutions:**
```bash
# Check if DockMon is running
docker ps | grep dockmon

# Check DockMon logs
docker logs dockmon

# Verify network connectivity
docker exec <reverse-proxy-container> ping dockmon

# Verify port (80 for HTTP mode, 443 for HTTPS passthrough)
docker exec dockmon netstat -tlnp
```

### Certificate Trust Issues (HTTPS Passthrough)

**Symptom:** Reverse proxy logs show certificate verification errors.

**Solution:** Configure your reverse proxy to trust self-signed certificates (see HTTPS Passthrough sections above).

**Traefik:**
```yaml
serversTransport:
  insecureSkipVerify: true  # Development only
```

**Caddy:**
```caddy
reverse_proxy https://dockmon:443 {
    transport http {
        tls_insecure_skip_verify
    }
}
```

**nginx:**
```nginx
proxy_ssl_verify off;
```

### OIDC Callback URL Is Missing the Port

**Symptom:** DockMon is served on a non-standard port (e.g. `https://dockmon.example.com:8314`)
and SSO fails at the provider with a redirect URI mismatch. The Settings page shows an amber
warning that the callback URL differs from your browser's URL.

**Cause:** Most nginx examples use `proxy_set_header Host $host;`, which drops the port. DockMon
then cannot tell which port the browser used.

**Solutions** (any one is enough):

1. Forward the port in the `Host` header:
   ```nginx
   proxy_set_header Host $host:$server_port;
   ```
2. Forward it separately:
   ```nginx
   proxy_set_header X-Forwarded-Port $server_port;
   ```
3. Declare the public origin including the port — DockMon takes the port from here when the
   hostname matches:
   ```yaml
   environment:
     - DOCKMON_CORS_ORIGINS=https://dockmon.example.com:8314
   ```
4. Set **Settings → Users & Access → OIDC → Callback URL override** to the exact URL registered
   with your provider (the full callback URL, ending in `/api/v2/auth/oidc/callback`). This wins
   over detection, for proxies that forward nothing usable.

The Callback URL shown in OIDC settings is always the value DockMon will actually send, so use it
to confirm the fix.

> **Multi-domain note:** when `DOCKMON_CORS_ORIGINS` is set, an `X-Forwarded-Host` naming a
> hostname it does not list is ignored (the declared origin is used instead), so that a
> client-supplied header cannot decide which host ends up in an OIDC redirect URI. List **every**
> hostname DockMon is reachable under. With `DOCKMON_CORS_ORIGINS` unset, the header is trusted as
> before.

### BASE_PATH Issues

**Symptom:** Subpath deployment shows 404 errors or broken assets.

**Solution:** Ensure `BASE_PATH` is set in **both** build args and environment variables:

```yaml
build:
  args:
    - BASE_PATH=/dockmon/  # Required for frontend build
environment:
  - BASE_PATH=/dockmon/  # Required for backend routing
```

Then rebuild the image:
```bash
docker compose build --no-cache
docker compose up -d
```

### Health Check Failures

**Symptom:** Docker health checks fail, container shows as "unhealthy".

**HTTP Mode:**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost/health"]
```

**HTTPS Passthrough Mode:**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "-k", "https://localhost:443/health"]  # -k for self-signed cert
```

---

## Additional Resources

- [Installation Guide](Installation.md)
- [First-Time Setup](First-Time-Setup.md)
- [Remote Docker Setup](Remote-Docker-Setup.md)
- [Security Guide](Security-Guide.md)
- [Troubleshooting](Troubleshooting.md)

---

**Need more help?** Open an issue on [GitHub](https://github.com/darthnorse/dockmon/issues) with your reverse proxy configuration and error logs.
