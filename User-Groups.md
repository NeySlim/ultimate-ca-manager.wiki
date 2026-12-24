# User Groups

**Version:** 3.10

Organize users into groups and grant permissions at the group level.

## Overview

Groups allow you to:
- Organize users by team or department
- Grant a set of permissions to every member at once
- Track membership from a single place
- Simplify user management

> **Note:** A member's **effective permissions are the union of their role's permissions, of their custom role's and of the permissions of every group they belong to**. See [User Management](User-Management) for roles.

## Accessing Groups

Open the **Users** module and click **Groups** in the page head (`/users?tab=groups`; **Accounts** goes back to the users). The **Groups** page lists each group with its description and member count, searchable by name and description; a click on a row opens the group in the inspector, with its members and the permissions it grants. Creating, editing and deleting groups and their members is reserved to the admin role.

![Groups page](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/groups.png)

## Creating Groups

1. Click **Create Group**
2. Enter:
   - **Name** - Unique group name
   - **Description** - Purpose of the group
   - **Permissions** - Optional set of permissions the group grants (see below)
3. Click **Create**

## Managing Members

1. Open the group in the inspector
2. Click **Manage members**
3. Move users between **Available Users** and **Group Members** (drag them, or use the buttons; **Remove all** empties the group)
4. Click **Save**: the result says how many were added and removed

## Group Properties

| Field | Description |
|-------|-------------|
| Name | Unique identifier |
| Description | Purpose/notes |
| Permissions | Permissions granted to every member, in addition to their own role |
| Members | List of users |
| Created | Creation timestamp |
| Updated | Last modification |

A new install starts with two groups, **Certificate Operators** and **Auditors**; edit them or create the groups that match your organization.

## Groups and Permissions

Group membership **adds permissions on top of the user's role**: when a request is authorized, UCM evaluates the union of the role's permissions, the user's [custom role](User-Management#custom-roles) (with the roles it inherits from) and the permissions of all groups the user is a member of. The login response reports the same effective set, so the UI gates on exactly what the API enforces.

- **Permission picker**: the group create/edit form includes a permission picker. It is limited to the *grantable* set: only `action:resource` scopes that some built-in role actually holds, and **never** `admin:*` scopes or the `*` wildcard: group membership can never be a path to administrator.
- **Group inspector**: clicking a group shows its members and the list of permissions it grants.
- For an administrator (`*`), groups add nothing, since they already have every permission.
- A group cannot grant what no built-in role below Admin holds, such as `read:private_keys` or `export:audit`; a custom role can. `read:dashboard` (the Overview) is grantable.
- The grantable set still contains sensitive permissions, for example `write:cas`, `write:settings` (SMTP, webhooks), `read:audit` (read and export the whole audit log), `write:approvals` and `write:key_recovery`. Adding a viewer to a group that grants them gives that viewer operator-level power. Review group permissions and membership changes like role changes.
- **Scope: CA** limits the permissions marked **CAs** to the CAs checked in the group. Since 3.10 `write:cas`, held on every CA, includes `read:cas` on every CA: a `read:cas` limited beside it is stored as held on every CA, and the editor shows it locked, **Included in Certificate Authorities: Write, on all CAs**. Removing `write:cas` later leaves `read:cas` on every CA. See [Permissions limited to chosen CAs](User-Management#permissions-limited-to-chosen-cas) ([#504](https://github.com/NeySlim/ultimate-ca-manager/issues/504)).
- Permissions that reach the database by another route (e.g. a restored backup) are filtered against the grantable set at evaluation time as well, so a group can never confer more than it is allowed to.

## API Access

```bash
# List groups
curl -X GET "https://ucm:8443/api/v2/groups" \
  -H "X-API-Key: $UCM_API_KEY"

# List the permissions a group may grant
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
- `permissions` is accepted on both `POST /api/v2/groups` and `PUT /api/v2/groups/{id}` (max 50 entries). Values outside the grantable set are rejected with `400`: use `GET /api/v2/groups/available-permissions` to discover the valid values.
- Creating, updating or deleting groups and managing members requires the admin role.

## Best Practices

1. **Use descriptive names** - Make group purpose clear
2. **Document membership criteria** - Who should be in each group
3. **Regular audits** - Review group memberships **and the permissions each group grants** periodically
4. **Principle of least privilege** - Keep each user's role minimal and grant task-specific extras through narrowly-scoped groups; remember that effective permissions are role ∪ groups

---

[← Back to Home](Home) | [User Management →](User-Management)
