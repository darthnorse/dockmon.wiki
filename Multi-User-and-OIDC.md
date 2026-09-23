# Multi-User & OIDC/SSO

> **New in v2.3.0:** DockMon supports multiple users with group-based permissions, API key authentication, and OIDC single sign-on.

DockMon's multi-user system gives you fine-grained control over who can do what. Users are organized into groups, and each group has a set of capabilities that determine access.

---

## Users

### Creating Users

1. Go to **Settings > Users**
2. Click **Create User**
3. Fill in:
   - **Username** (required, unique)
   - **Password** (required, strong password enforced)
   - **Display Name** (optional, shown in the UI)
   - **Email** (optional, used for OIDC matching)
   - **Groups** (required, at least one)
4. Click **Create**

New users must change their password on first login.

### Managing Users

From **Settings > Users**, administrators can:

- **Edit** a user's display name, email, and group memberships
- **Reset password** (forces password change on next login)
- **Delete** a user (cannot delete yourself or the last administrator)

### Account Lockout

After 5 failed login attempts, an account is locked for 15 minutes. This applies to both local and OIDC users.

---

## Groups & Permissions

### How Groups Work

Users can belong to **multiple groups**. A user's effective permissions are the **union** of all permissions from all their groups.

### Default Groups

DockMon ships with three system groups that cannot be deleted:

| Group | Description |
|-------|-------------|
| **Administrators** | Full access to all features and settings |
| **Operators** | Can manage containers, stacks, hosts, and alerts. Cannot manage users or system settings |
| **Read Only** | View-only access to containers, hosts, events, and logs |

### Custom Groups

Create custom groups to match your team's needs:

1. Go to **Settings > Groups**
2. Click **Create Group**
3. Name the group and select capabilities

### Capabilities

Capabilities control access to specific features:

| Category | Capabilities | Description |
|----------|-------------|-------------|
| **Hosts** | `hosts.view`, `hosts.manage` | View and manage Docker hosts |
| **Containers** | `containers.view`, `containers.operate`, `containers.shell`, `containers.update`, `containers.logs`, `containers.view_env` | Container monitoring, operations, shell access, updates, logs, and environment variables |
| **Stacks** | `stacks.view`, `stacks.edit`, `stacks.deploy`, `stacks.view_env` | Stack management and deployment |
| **Alerts** | `alerts.view`, `alerts.manage` | View and configure alert rules |
| **Notifications** | `notifications.view`, `notifications.manage` | View and configure notification channels |
| **Health Checks** | `healthchecks.view`, `healthchecks.manage`, `healthchecks.test` | Health check configuration and testing |
| **Updates** | `policies.view`, `policies.manage` | Container update policies |
| **Events** | `events.view` | View event log |
| **Batch Ops** | `batch.view`, `batch.create` | Bulk container operations |
| **Agents** | `agents.view`, `agents.manage` | Remote agent management |
| **Registry** | `registry.view`, `registry.manage` | Private registry credentials |
| **Settings** | `settings.manage` | System settings |
| **Users** | `users.manage` | User management |
| **Groups** | `groups.manage` | Group management, including host visibility scopes |
| **Tags** | `tags.view`, `tags.manage` | View and edit host and container tags (`tags.manage` can change which hosts a scoped group sees — see below) |
| **OIDC** | `oidc.manage` | OIDC/SSO configuration |
| **Audit** | `audit.view` | View the audit log |
| **API Keys** | `apikeys.manage_other` | Manage other users' API keys |

### Host Visibility

A group can be **scoped to host tags** so its members see only the hosts carrying one of those tags — their containers, events, alerts, stacks and everything else on those hosts. Edit the group and use the **Host visibility** field. An empty field means unrestricted, which is how all groups start.

Two rules to keep in mind: a user's visible hosts are the **union** across all their groups, and any unrestricted group makes the user unrestricted. Full details, examples and troubleshooting: [Host Visibility](Host-Visibility).

---

## API Keys

API keys provide programmatic access to DockMon. Each key inherits permissions from a single group, including that group's host visibility scope.

See [API Access](API-Access) for full documentation on creating and using API keys.

---

## OIDC / Single Sign-On (SSO)

DockMon supports **OpenID Connect (OIDC)** for single sign-on with external identity providers.

### Supported Providers

Any OIDC-compliant provider works, including:

- **Authentik**
- **Keycloak**
- **Okta**
- **Microsoft Entra ID** (Azure AD)
- **Auth0**
- **PocketID**
- **Zitadel**

### Setting Up OIDC

#### Step 1: Configure Your Identity Provider

Create a new application/client in your IdP with these settings:

| Setting | Value |
|---------|-------|
| **Application Type** | Web Application |
| **Grant Type** | Authorization Code |
| **Redirect URI** | `https://your-dockmon-url/api/v2/auth/oidc/callback` |
| **Scopes** | `openid profile email` (add `groups` only if your provider requires it — see provider guides below) |

Note the **Client ID** and **Client Secret** from your IdP.

#### Step 2: Configure DockMon

1. Go to **Settings > OIDC**
2. Toggle **Enable OIDC**
3. Fill in:
   - **Provider URL**: Your IdP's base URL (must be HTTPS)
   - **Client ID**: From your IdP
   - **Client Secret**: From your IdP
   - **Scopes**: See [Provider-Specific Setup](#provider-specific-setup) below
   - **Groups Claim**: The token claim containing group/role info (default: `groups`)
4. Click **Test Connection** to verify connectivity and credentials
5. Click **Save Configuration**

**Test Connection** validates both provider discovery and client credentials. Results:
- **Green**: Discovery and credentials are valid
- **Yellow**: Discovery succeeded but credentials couldn't be verified (common when the provider doesn't support the `client_credentials` grant — your credentials may still be correct for login)
- **Red**: Discovery failed or credentials are invalid

#### Step 3: Test Login

1. Log out of DockMon
2. On the login page, click **Sign in with SSO**
3. You'll be redirected to your IdP to authenticate
4. After successful authentication, you'll be redirected back to DockMon

---

## Provider-Specific Setup

### Authentik

**Provider URL:** `https://authentik.example.com/application/o/your-app-slug/`

**Scopes:** `openid profile email groups`

**Groups Claim:** `groups` (default)

Authentik includes group membership automatically when the `groups` scope is requested. No additional mapper configuration needed.

> **Note:** Some Authentik versions reject PKCE combined with a client secret. If you get errors during SSO callback, enable **Disable PKCE with Client Secret** in DockMon's OIDC settings.

### Keycloak

**Provider URL:** `https://keycloak.example.com/realms/your-realm`

**Scopes:** `openid profile email` (do **not** add `groups` — Keycloak doesn't have a `groups` scope by default)

**Groups Claim:** `groups`

**Client ID:** The short name you gave the client (e.g., `dockmon`) — visible at the top of the client settings page. This is **not** a long random string like other providers.

Keycloak requires a token mapper to include group/role information in the token. You have two options:

#### Option A: Realm Roles (Recommended)

This is the simplest approach. Keycloak realm roles appear in the token via a mapper.

1. **Create realm roles** matching your DockMon group mappings:
   - Go to **Realm roles** > **Create role**
   - Create roles like `dockmon-admins`, `dockmon-operators`, etc.
2. **Assign roles to users:**
   - Go to **Users** > select user > **Role mapping** tab
   - Assign the appropriate realm roles
3. **Add a token mapper** to your client:
   - Go to **Clients** > your client > **Client scopes** tab
   - Click the dedicated scope (e.g., `dockmon-dedicated`)
   - Click **Add mapper** > **By configuration** > **User Realm Role**
   - **Name:** `groups`
   - **Token Claim Name:** `groups`
   - **Claim JSON Type:** String
   - **Multivalued:** ON
   - **Add to ID token:** ON
   - **Add to userinfo:** ON
   - Click **Save**

#### Option B: Keycloak Groups

If your Keycloak version supports the "Group Membership" mapper type:

1. **Create groups** in Keycloak (sidebar > **Groups**)
2. **Add users to groups** (Users > select user > **Groups** tab)
3. **Add a Group Membership mapper** to your client:
   - Go to **Clients** > your client > **Client scopes** tab
   - Click the dedicated scope
   - Click **Add mapper** > **By configuration** > **Group Membership**
   - **Name:** `groups`
   - **Token Claim Name:** `groups`
   - **Full group path:** OFF (important — DockMon expects flat names, not `/path/to/group`)
   - **Add to ID token:** ON
   - **Add to userinfo:** ON
   - Click **Save**

### Okta

**Provider URL:** `https://your-org.okta.com`

**Scopes:** `openid profile email groups`

**Groups Claim:** `groups`

In Okta, add a "groups" claim to the ID token:
1. Go to **Security** > **API** > **Authorization Servers**
2. Select your authorization server > **Claims** tab
3. Add a claim: Name `groups`, Include in `ID Token`, Value type `Groups`, Filter `Matches regex` `.*`

### Microsoft Entra ID (Azure AD)

**Provider URL:** `https://login.microsoftonline.com/your-tenant-id/v2.0`

**Scopes:** `openid profile email`

**Groups Claim:** `groups`

Entra ID can include security group membership in tokens:
1. In your app registration, go to **Token configuration**
2. Click **Add groups claim**
3. Select **Security groups**
4. For ID token, choose **Group ID**

Note: Entra ID sends group **Object IDs** (GUIDs), not names. Your DockMon group mappings must use these GUIDs as the OIDC value.

### PocketID

**Provider URL:** `https://pocketid.example.com`

**Scopes:** `openid profile email groups`

**Groups Claim:** `groups`

PocketID includes groups automatically when the `groups` scope is requested. No additional configuration needed.

### OIDC Options

#### SSO Default

When enabled, the login page shows the SSO button prominently with local login available as a secondary option. Useful when most users authenticate via SSO.

#### Disable PKCE with Client Secret

Some providers (e.g., certain Authentik versions) reject the combination of PKCE and a client secret. Enable this option if you get errors during the SSO callback.

#### Callback URL Override

Leave empty to derive the callback URL from the incoming request. Set it when a reverse proxy does not forward the public host, scheme, or port — for example when DockMon is served on a non-standard port and the detected URL is missing it. The value is sent to the provider verbatim, so it must match the redirect URI registered there exactly.

It must be the **full callback URL**, not just the origin — it has to end with `/api/v2/auth/oidc/callback` (a base path in front of that is fine). A bare origin would send the provider's response to a page that never completes the login. Credentials in the URL (`https://user@host/...`) are rejected.

#### Groups Claim

The JWT claim name that contains group membership information. Default is `groups`. This must match the **Token Claim Name** configured in your provider's mapper.

| Provider | Common Claim Name | Notes |
|----------|------------------|-------|
| Authentik | `groups` | Automatic with `groups` scope |
| Keycloak | `groups` | Requires a token mapper (see [Keycloak setup](#keycloak)) |
| Okta | `groups` | Requires a groups claim in the authorization server |
| Entra ID | `groups` | Sends group Object IDs, not names |
| PocketID | `groups` | Automatic with `groups` scope |
| Auth0 | Custom | Configure in Auth0 Actions/Rules |

---

## OIDC Group Mapping

Map groups from your identity provider to DockMon groups for automatic permission assignment.

### How It Works

1. When a user logs in via OIDC, DockMon reads their group claims from the ID token
2. Each claim value is matched against your configured group mappings
3. The user is added to **all** matching DockMon groups
4. If no claims match, the user is assigned to the **default group**

Group membership is **synced on every login** - if you change group mappings in your IdP or in DockMon, changes take effect on the user's next login.

### Creating Mappings

1. Go to **Settings > OIDC > Group Mappings**
2. Click **Add Mapping**
3. Enter:
   - **OIDC Value**: The exact group name/value from your IdP (e.g., `dockmon-admins`)
   - **DockMon Group**: The target group in DockMon (e.g., `Administrators`)
   - **Priority**: Evaluation order (lower = higher priority)
4. Click **Save**

### Example Mapping

| OIDC Group Value | DockMon Group | Priority |
|------------------|---------------|----------|
| `dockmon-admins` | Administrators | 1 |
| `dockmon-ops` | Operators | 2 |
| `dockmon-viewers` | Read Only | 3 |

A user who belongs to both `dockmon-admins` and `dockmon-ops` in the IdP will be added to both **Administrators** and **Operators** in DockMon, receiving the union of both groups' capabilities.

### Default Group

If a user's OIDC groups don't match any mapping, they are assigned to the **default group** configured in the OIDC settings. This is typically set to **Read Only** to grant minimum access.

---

## User Approval Workflow

For organizations that want to control which OIDC users can access DockMon, you can require admin approval for new users.

### Enabling Approval

1. Go to **Settings > OIDC > User Approval**
2. Toggle **Require approval for new OIDC users**
3. Optionally select **notification channels** to be notified when a new user is pending

### How It Works

1. A new user logs in via OIDC for the first time
2. Their account is created but marked as **pending approval**
3. The user sees a message: *"Your account is pending admin approval"*
4. Configured notification channels receive an alert about the pending user
5. An admin goes to **Settings > Users** and approves the user (individually or in bulk)
6. The user can now log in

### Approving Users

- A badge on the **Settings** sidebar icon shows the number of pending users
- Go to **Settings > Users** to see pending users marked with a "Pending" badge
- Click **Approve** on individual users, or use **Approve All** for batch approval

---

## SSO-Only Mode (Disable Local Login)

Once SSO is working, you can enforce it as the **only** way to sign in by disabling local username/password login. When local login is disabled:

- The login page no longer shows the password form — only the **Sign in with SSO** button.
- Password logins are **rejected by the server**, not just hidden in the UI. A direct API login attempt returns a generic `401`, so it can't be bypassed by skipping the frontend.
- **API keys are unaffected** — they use a separate endpoint, so automation and integrations keep working.
- **Existing local sessions are not terminated.** Anyone already signed in with a password stays logged in until their session expires or the container restarts.

> **SSO-Only vs. SSO Default:** these are different. [**SSO Default**](#sso-default) is cosmetic — it makes the SSO button prominent while *keeping* local login available. **SSO-Only mode** (this section) actually *disables* local login.

### Controlling It from the UI

Go to **Settings > OIDC** — the **SSO-only sign-in** panel has a toggle, **"Disable local (username/password) login."**

- **Turning it on** prompts for confirmation (it reminds you existing sessions stay active and API keys are unaffected), then enforces SSO-only immediately.
- **Turning it off** re-enables password login immediately.

For safety, the UI **refuses to enable SSO-only** (you'll see an error) unless both are true:

- OIDC is enabled and configured (provider URL + client ID), **and**
- at least one **approved OIDC user has an admin capability** (`users.manage`, `groups.manage`, `oidc.manage`, or `settings.manage`).

This guard prevents you from locking yourself out. There is no "force" option in the UI — if you genuinely need to bypass the guard, use the CLI's `--force` (below).

> **Don't disable OIDC while SSO-only is on.** DockMon also blocks the reverse footgun: while local login is disabled, the OIDC settings page won't let you turn OIDC off or clear its provider URL / client ID (that would leave no way in). Re-enable local login first.

#### When the toggle is read-only

If you've set the `DOCKMON_FORCE_LOCAL_LOGIN` environment variable, local login is forced on regardless of this setting, so the toggle is disabled and shows an amber notice. Remove that env var (and restart) to control the setting from the UI again.

### CLI Control + Break-Glass

The same setting is available from the Docker host — handy for automation and as the break-glass path if SSO breaks and you can't reach the UI. `dockmon` is the default container name; change it if yours differs.

```bash
docker exec dockmon python backend/manage_auth.py status
docker exec dockmon python backend/manage_auth.py disable-local-login
docker exec dockmon python backend/manage_auth.py enable-local-login
```

`status` example output:

```
Local login: ENABLED
  DB flag (oidc_config.local_login_disabled): False
  DOCKMON_FORCE_LOCAL_LOGIN override active:  False
  OIDC usable as a login path:                True
  Approved OIDC admin present:                True
```

`disable-local-login` enforces the same guard as the UI; add `--force` to bypass it (a warning prints if that would leave you without a usable SSO admin).

### Break-Glass Recovery

If SSO breaks while local login is disabled and you can't sign in, restore password login from the host with **either**:

1. **The CLI:**
   ```bash
   docker exec dockmon python backend/manage_auth.py enable-local-login
   ```
2. **The environment override** — add this to your `docker-compose.yml` and restart:
   ```yaml
   environment:
     - DOCKMON_FORCE_LOCAL_LOGIN=true
   ```
   While this variable is set, local login is forced **on** regardless of the stored setting. It's meant as an emergency override: once you've recovered, remove it (and run `enable-local-login` if you want the change to stick) so the stored setting takes effect again.

> The effective state is **disabled only when** the stored flag is set **and** `DOCKMON_FORCE_LOCAL_LOGIN` is *not* set. The `status` command shows both inputs so you can see exactly why local login is on or off.

---

## Security Considerations

### OIDC Security

- All OIDC communication uses **HTTPS** (enforced)
- Authorization uses **PKCE** (Proof Key for Code Exchange) for code flow security
- **State** parameter prevents CSRF attacks
- **Nonce** parameter prevents replay attacks
- ID tokens are verified against the provider's **JWKS** (JSON Web Key Set)
- Client secrets are **encrypted at rest** in the database

### Local vs OIDC Users

| Feature | Local Users | OIDC Users |
|---------|------------|------------|
| Password management | Managed in DockMon | Managed by IdP |
| Group assignment | Manual by admin | Automatic via group mapping (synced on login) |
| Account creation | Admin creates manually | Auto-provisioned on first SSO login |
| MFA | Not built-in | Handled by IdP |

### Best Practices

- Use **group mappings** to automate permission assignment rather than manually managing OIDC user groups
- Set the **default group** to the most restrictive group (e.g., Read Only)
- Enable **user approval** if you want to vet new users before granting access
- Use **SSO default** when most of your team uses the identity provider
- Test your OIDC configuration with the **Test Connection** button before saving
- The first OIDC user to log in is automatically assigned to **Administrators** regardless of group mappings, ensuring you always have admin access

---

## Troubleshooting

### "SSO authentication failed"

- Check DockMon logs for the specific error
- Verify the **Provider URL** is correct and accessible from the DockMon server
- Ensure the **Client ID** and **Client Secret** match your IdP configuration
- Confirm the **Redirect URI** in your IdP matches exactly the **Callback URL** shown in DockMon's
  OIDC settings — that field is the value DockMon actually sends

### Redirect URI mismatch behind a reverse proxy

If the OIDC settings page warns that the Callback URL differs from your browser's URL, the proxy is
not forwarding the public origin — most often the port, because `proxy_set_header Host $host;`
drops it.

Fix it at the proxy (`Host $host:$server_port` or `X-Forwarded-Port $server_port`), declare the
origin in `DOCKMON_CORS_ORIGINS` including the port, or set the **Callback URL override** field to
the exact URL registered with your provider. See
[Reverse Proxy Deployment](Reverse-Proxy-Deployment) for details.

### "Invalid scopes" error

Your provider doesn't support one of the requested scopes. Common cause: requesting `groups` as a scope when the provider doesn't have it (e.g., Keycloak).

- Check the **Scopes** field in DockMon's OIDC settings
- Use only scopes your provider supports — check the provider's discovery document (`/.well-known/openid-configuration` > `scopes_supported`)
- For Keycloak, use `openid profile email` (the `groups` claim comes from a mapper, not a scope)

### "Client not found" from provider

The **Client ID** in DockMon doesn't match any client in your provider.

- For Keycloak: The Client ID is the short name you gave the client (e.g., `dockmon`), **not** the client secret
- For Authentik/PocketID: Both Client ID and Client Secret are long random strings — make sure they're not swapped

### "Your account is pending admin approval"

- This is expected when **Require Approval** is enabled
- Ask an administrator to approve your account in **Settings > Users**

### Users not getting expected permissions

- Check that **group mappings** are configured correctly with the exact values your provider sends
- Verify the **Groups Claim** field matches the **Token Claim Name** in your provider's mapper
- Check DockMon logs for `OIDC groups detail` entries to see what values are actually being received
- For Keycloak: make sure you have a token mapper configured (realm roles or group membership) — see [Keycloak setup](#keycloak)
- Remember that groups are synced on **every login** — ask the user to log out and back in
- If no mappings match, the user gets the **default group**

### Test Connection shows yellow "unauthorized_client" warning

This is normal. It means your provider doesn't support the `client_credentials` grant type for this client (e.g., Keycloak without "Service account roles" enabled). Your credentials are likely correct for the authorization code flow used during login. Try logging in via SSO to confirm.

### PKCE errors during callback

- Some providers don't support PKCE with a client secret
- Try enabling **Disable PKCE with Client Secret** in OIDC settings

### Provider URL validation fails

- The URL must use **HTTPS** (HTTP is not allowed)
- The URL must point to the OIDC discovery endpoint's base (the `/.well-known/openid-configuration` is appended automatically)
- Ensure the DockMon server can reach the provider (check firewalls, DNS)
