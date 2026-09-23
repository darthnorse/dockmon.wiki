# Host Visibility (Tag-Based Access)

Restrict which Docker hosts a group of users can see, using host tags. Available from **v2.5.0**.

---

## Overview

By default every user sees every host. With host visibility you can scope a group to one or more **host tags**; members of that group then see only the hosts that carry at least one of those tags — and nothing about the others.

Typical uses:

- **Teams on a shared DockMon** — the web team sees the web servers, the data team sees the database hosts, admins see everything.
- **Customers or tenants** — an MSP runs one DockMon for several clients; each client's users see only their own hosts.
- **Large OIDC fleets** — SSO users are mapped into groups automatically, and each group's scope decides what they see.

Everything on a hidden host is hidden with it: its containers, events, stats, alerts, updates, stacks, deployments, logs and shell. There is nothing to configure per container.

---

## Setting It Up

Two steps: tag the hosts, then scope the group.

### Step 1: Tag the Hosts

1. Open a host — click it on the dashboard or in **Hosts** to open the host details
2. In the **Tags** section, click **+ Edit** and add a tag, for example `team-web` or `customer-acme`
3. Repeat for every host the group should see

A host can carry several tags, so one host can be visible to several groups. Only **host** tags count here; container tags (see [Container Tagging](Container-Tagging)) are for organizing and filtering and do not affect visibility.

### Step 2: Scope the Group

1. Go to **Settings > Groups**
2. Create a group or edit an existing one
3. In the **Host visibility** field, select one or more tags
4. Save

The field only offers tags that are currently on at least one host, so tag a host before scoping a group. Leaving the field **empty means unrestricted** — the group sees all hosts, which is how every existing group behaves until you change it.

### Step 3: Assign Users

Add users to the group (**Settings > Users** or the group's members list). Users who are already logged in see the change immediately — their open sessions update without a page reload.

---

## How Visibility Is Calculated

- **Union across groups.** A user in several groups sees every host any of their groups can see. If **any** of their groups is unrestricted, they see everything — so a scoped user must not also be in an unrestricted group such as *Read Only* or *Operators*.
- **Empty scope = unrestricted.** A group with no tags selected has no restriction at all. To give a group access to *nothing*, scope it to a tag that no host carries.
- **Visibility is not permission.** What a user can *do* on the hosts they see is still decided by the group's capabilities. A scoped group with `containers.operate` can restart containers on its hosts; a scoped group with only view capabilities cannot.
- **API keys** follow the scope of the single group they belong to. See [API Access](API-Access).
- **OIDC users** get their groups from [OIDC group mapping](Multi-User-and-OIDC#oidc-group-mapping) on every login; the mapped groups' scopes apply.
- **Administrators** should stay unrestricted. Nothing prevents scoping the Administrators group, but a scoped admin still cannot fix what they cannot see.

---

## What a Scoped User Experiences

- Host lists, the dashboard, container tables, events, alerts, stacks and deployments only include their hosts.
- Live updates (the WebSocket feed) are filtered per connection, so a hidden host never appears even briefly.
- Opening a hidden host directly — for example from an old bookmark or by typing its URL — returns **404 Not Found**, exactly as if the host did not exist. Hidden hosts are not distinguishable from nonexistent ones.
- Changes apply live: re-tagging a host, editing a group's scope, or moving a user between groups updates every open session at once. A user who loses access to a host mid-session sees it disappear; an open container shell on that host is closed.

---

## Things to Know

**Tags are a trust boundary.** A user with `tags.manage` can add any tag to a host they can see, including a tag that another group is scoped to — which makes that host visible to the other group. Give `tags.manage` only to people you would trust to change the scoping itself. `groups.manage` can scope any group, including its own.

**New hosts are not auto-tagged.** A scoped user with `hosts.manage` can add a host, but will not see it until an administrator (or someone who can see it) tags it appropriately. This is deliberate: auto-tagging would silently widen other groups' visibility.

**Scope tags cannot be deleted while in use.** A tag that a group is scoped to survives being removed from every host and is skipped by the automatic tag cleanup. Losing a scope is always an explicit action: edit the group.

**System alerts are admin-only.** Alerts and events that are not about a single host (for example an alert rule that failed to evaluate across several hosts) are shown only to unrestricted users, because their text names hosts.

**Alert rules with explicit host selections** must only name hosts the editor can see; rules that target *all hosts* or select by tag are unaffected.

**Some read-only surfaces still reveal tag names or host names** to users who hold the relevant management capability — the tag suggestion lists, alert rule selectors under `alerts.manage`, and the audit log under `audit.view`. None of them expose live state or allow actions on hidden hosts. If that matters for your setup, keep those capabilities with administrators.

---

## Example: Two Teams, One Shared Host

| Host | Tags |
|------|------|
| `web-01` | `team-web` |
| `web-02` | `team-web` |
| `db-01` | `team-data` |
| `shared-tools` | `team-web`, `team-data` |

| Group | Host visibility | Members see |
|-------|-----------------|-------------|
| Web Team | `team-web` | `web-01`, `web-02`, `shared-tools` |
| Data Team | `team-data` | `db-01`, `shared-tools` |
| Administrators | *(empty)* | all four |

A user in both Web Team and Data Team sees all four hosts.

---

## API

Everything above is available through the API (see [API Access](API-Access)); an API key needs `groups.manage`.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/v2/groups/host-tags` | Tags currently on at least one host, with ids |
| `GET` | `/api/v2/groups/{group_id}/tag-scopes` | The group's scope: `{"group_id": 3, "tag_ids": [...]}` |
| `PUT` | `/api/v2/groups/{group_id}/tag-scopes` | Replace the scope: body `{"tag_ids": [...]}`; an empty list makes the group unrestricted |
| `PATCH` | `/api/hosts/{host_id}/tags` | Add or remove host tags: `{"tags_to_add": [...], "tags_to_remove": [...]}` |

Example — scope group 3 to the `team-web` tag:

```bash
# Find the tag id
curl -s -H "Authorization: Bearer dockmon_..." https://dockmon.local:8001/api/v2/groups/host-tags

# Apply the scope
curl -s -X PUT -H "Authorization: Bearer dockmon_..." -H "Content-Type: application/json" \
  -d '{"tag_ids": ["<tag id>"]}' https://dockmon.local:8001/api/v2/groups/3/tag-scopes
```

---

## Troubleshooting

### A scoped user still sees every host

One of their groups is unrestricted. Check **Settings > Users** for the user's group list; every group they belong to must have a host visibility scope. The default *Read Only* and *Operators* groups are unrestricted.

### A scoped user sees nothing

Their group's tags are not on any host (perhaps the tag was removed from the hosts), or the user was expected to be in a different group. Check the host's Tags section and the group's **Host visibility** field.

### The Host visibility field is empty or says "No host tags yet"

No host carries any tag. Tag at least one host first; the field lists only tags in use on hosts.

### A user can see a host you did not intend

Someone with `tags.manage` may have added the group's scope tag to that host. The audit log records tag changes.

### A host I just added is missing

Scoped users do not see new hosts until the host carries one of their tags. Ask an administrator to tag it.

---

## Related Documentation

- [Multi-User & OIDC](Multi-User-and-OIDC) — users, groups, capabilities, OIDC group mapping
- [Managing Hosts](Managing-Hosts) — adding hosts and editing host tags
- [Container Tagging](Container-Tagging) — container tags (organizing and filtering only)
- [API Access](API-Access) — API keys and their group scope
