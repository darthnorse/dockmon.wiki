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
| **Groups** | `groups.manage` | Group management |
| **OIDC** | `oidc.manage` | OIDC/SSO configuration |

---

## API Keys

API keys provide programmatic access to DockMon. Each key inherits permissions from a single group.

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
| **Scopes** | `openid profile email groups` |

Note the **Client ID** and **Client Secret** from your IdP.

#### Step 2: Configure DockMon

1. Go to **Settings > OIDC**
2. Toggle **Enable OIDC**
3. Fill in:
   - **Provider URL**: Your IdP's base URL (must be HTTPS)
     - Authentik: `https://authentik.example.com/application/o/dockmon/`
     - Keycloak: `https://keycloak.example.com/realms/your-realm`
     - Okta: `https://your-org.okta.com`
     - Entra ID: `https://login.microsoftonline.com/your-tenant-id/v2.0`
   - **Client ID**: From your IdP
   - **Client Secret**: From your IdP
   - **Scopes**: Usually `openid profile email groups` (adjust per provider)
4. Click **Test Connection** to verify connectivity
5. Click **Save Configuration**

#### Step 3: Test Login

1. Log out of DockMon
2. On the login page, click **Sign in with SSO**
3. You'll be redirected to your IdP to authenticate
4. After successful authentication, you'll be redirected back to DockMon

### OIDC Options

#### SSO Default

When enabled, the login page shows the SSO button prominently with local login available as a secondary option. Useful when most users authenticate via SSO.

#### Disable PKCE with Client Secret

Some providers (e.g., certain Authentik versions) reject the combination of PKCE and a client secret. Enable this option if you get errors during the SSO callback.

#### Groups Claim

The JWT claim name that contains group membership information. Default is `groups`. Some providers use different claim names:

| Provider | Common Claim Name |
|----------|------------------|
| Authentik | `groups` |
| Keycloak | `groups` or `resource_access` |
| Okta | `groups` |
| Entra ID | `groups` |
| Auth0 | Custom (configure in Auth0) |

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
- Confirm the **Redirect URI** in your IdP matches exactly: `https://your-dockmon-url/api/v2/auth/oidc/callback`

### "Your account is pending admin approval"

- This is expected when **Require Approval** is enabled
- Ask an administrator to approve your account in **Settings > Users**

### Users not getting expected permissions

- Check that **group mappings** are configured correctly
- Verify the **groups claim name** matches what your IdP sends (check IdP token preview)
- Remember that groups are synced on **every login** - ask the user to log out and back in
- If no mappings match, the user gets the **default group**

### PKCE errors during callback

- Some providers don't support PKCE with a client secret
- Try enabling **Disable PKCE with Client Secret** in OIDC settings

### Provider URL validation fails

- The URL must use **HTTPS** (HTTP is not allowed)
- The URL must point to the OIDC discovery endpoint's base (the `/.well-known/openid-configuration` is appended automatically)
- Ensure the DockMon server can reach the provider (check firewalls, DNS)
