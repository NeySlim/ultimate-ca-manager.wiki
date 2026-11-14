# User Groups

**Version:** 2.254.1

Organize users into groups and grant permissions at the group level.

## Overview

Groups allow you to:
- Organize users by team or department
- Grant a set of permissions to every member at once
- Track membership from a single place
- Simplify user management

> **Note:** A member's **effective permissions are the union of their role's permissions, of their custom role's (applied since 2.243) and of the permissions of every group they belong to**. Group permissions have been enforced since v2.201; since v2.204 they can also be managed from the UI (the group form previously only exposed name and description). See [User-Management](User-Management) for roles.

## Accessing Groups

Navigate to **Administration → Users**, **Groups** tab. Creating, editing and deleting groups and their members is reserved to the admin role.

## Creating Groups

1. Click **Create Group**
2. Enter:
   - **Name** - Unique group name
   - **Description** - Purpose of the group
   - **Permissions** - Optional set of permissions the group grants (see below)
3. Click **Create**

## Managing Members

### Add Users to Group
1. Click on a group
2. Click **Members**
3. Select users in the available list and click **Add selected**
4. Click **Save**

### Remove Users from Group
1. Click on a group
2. Click **Members**, select user(s) in the member list and click **Remove selected**
3. Click **Save**

## Group Properties

| Field | Description |
|-------|-------------|
| Name | Unique identifier |
| Description | Purpose/notes |
| Permissions | Permissions granted to every member (since v2.204 in the UI) |
| Members | List of users |
| Created | Creation timestamp |
| Updated | Last modification |

A new install starts with two groups, **Certificate Operators** and **Auditors**; edit them or create the groups that match your organization.

## Groups and Permissions

Since v2.201, group membership **adds permissions on top of the user's role**: when a request is authorized, UCM evaluates the union of the role's permissions, the user's [custom role](User-Management#custom-roles) (since 2.243) and the permissions of all groups the user is a member of. The login response reports the same effective set, so the UI gates on exactly what the API enforces.

- **Permission picker (since v2.204)** — the group create/edit form includes a permission picker. It is limited to the *grantable* set: only `action:resource` scopes that some built-in role actually holds, and **never** `admin:*` scopes or the `*` wildcard — group membership can never be a path to administrator.
- **Group detail panel** — clicking a group shows its members and the list of permissions it grants.
- For an administrator (`*`), groups add nothing, since they already have every permission.
- A group cannot grant what no built-in role below Admin holds, such as `read:private_keys` or `export:audit`; a custom role can (since 2.243).
- The grantable set still contains sensitive permissions, for example `write:cas`, `write:settings` (SMTP, webhooks), `read:audit` (read and export the whole audit log), `write:approvals` and `write:key_recovery`. Adding a viewer to a group that grants them gives that viewer operator-level power. Review group permissions and membership changes like role changes.
- Permissions that reach the database by another route (e.g. a restored backup) are filtered against the grantable set at evaluation time as well, so a group can never confer more than it is allowed to.

## API Access

```bash
# List groups
curl -X GET "https://ucm:8443/api/v2/groups" \
  -H "X-API-Key: $UCM_API_KEY"

# List the permissions a group may grant (since v2.204)
curl -X GET "https://ucm:8443/api/v2/groups/available-permissions" \
  -H "X-API-Key: $UCM_API_KEY"

# Create group with permissions (the "permissions" array is optional)
curl -X POST "https://ucm:8443/api/v2/groups" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "DevOps", "description": "DevOps team", "permissions": ["read:certificates", "write:certificates"]}'

# Update a group (name, description and/or permissions)
curl -X PUT "https://ucm:8443/api/v2/groups/{id}" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"permissions": ["read:certificates"]}'

# Get group members
curl -X GET "https://ucm:8443/api/v2/groups/{id}/members" \
  -H "X-API-Key: $UCM_API_KEY"

# Add user to group
curl -X POST "https://ucm:8443/api/v2/groups/{id}/members" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 123}'

# Remove user from group
curl -X DELETE "https://ucm:8443/api/v2/groups/{id}/members/{user_id}" \
  -H "X-API-Key: $UCM_API_KEY"

# Delete group
curl -X DELETE "https://ucm:8443/api/v2/groups/{id}" \
  -H "X-API-Key: $UCM_API_KEY"
```

Notes:
- `permissions` is accepted on both `POST /api/v2/groups` and `PUT /api/v2/groups/{id}` (max 50 entries). Values outside the grantable set are rejected with `400` — use `GET /api/v2/groups/available-permissions` to discover the valid values.
- Creating, updating or deleting groups and managing members requires the admin role.

## Best Practices

1. **Use descriptive names** - Make group purpose clear
2. **Document membership criteria** - Who should be in each group
3. **Regular audits** - Review group memberships **and the permissions each group grants** periodically
4. **Principle of least privilege** - Keep each user's role minimal and grant task-specific extras through narrowly-scoped groups; remember that effective permissions are role ∪ groups

---

[← Back to Home](Home) | [User Management →](User-Management)
