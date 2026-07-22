# User Groups

**Version:** 2.200

Organize users into groups for easier management and access control.

## Overview

Groups allow you to:
- Organize users by team or department
- Track membership from a single place
- Simplify user management

> **Note:** Groups are an organizational feature. They do **not** grant roles or RBAC permissions — authorization is determined solely by each user's individual role. See [User-Management](User-Management).

## Accessing Groups

Navigate to **Users** > **Groups** tab.

## Creating Groups

1. Click **Create Group**
2. Enter:
   - **Name** - Unique group name
   - **Description** - Purpose of the group
3. Click **Create**

## Managing Members

### Add Users to Group
1. Click on a group
2. Click **Add Members**
3. Select users from the list
4. Click **Add**

### Remove Users from Group
1. Click on a group
2. Select user(s) to remove
3. Click **Remove from Group**

## Group Properties

| Field | Description |
|-------|-------------|
| Name | Unique identifier |
| Description | Purpose/notes |
| Members | List of users |
| Created | Creation timestamp |
| Updated | Last modification |

No groups are created by default — create the groups that match your organization.

## Groups and Permissions

Group membership does **not** change what a user is allowed to do. UCM authorization is evaluated exclusively from the user's own role (admin / operator / auditor / viewer / custom) — see [User-Management](User-Management). Use groups to document team structure and to review accounts together, not to assign access.

## API Access

```bash
# List groups
curl -X GET "https://ucm:8443/api/v2/groups" \
  -H "X-API-Key: $UCM_API_KEY"

# Create group
curl -X POST "https://ucm:8443/api/v2/groups" \
  -H "X-API-Key: $UCM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "DevOps", "description": "DevOps team"}'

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

## Best Practices

1. **Use descriptive names** - Make group purpose clear
2. **Document membership criteria** - Who should be in each group
3. **Regular audits** - Review group memberships periodically
4. **Principle of least privilege** - Assign each user the minimal role needed (roles are per-user, not per-group)

---

[← Back to Home](Home) | [User Management →](User-Management)
