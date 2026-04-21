# User Groups

**Version:** 2.127

Organize users into groups for easier management and access control.

## Overview

Groups allow you to:
- Organize users by team, role, or department
- Apply permissions to multiple users at once
- Simplify user management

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
| Role | Role assigned to all group members |
| Members | List of users |
| Created | Creation timestamp |
| Updated | Last modification |

## Default Groups

| Group | Role | Description |
|-------|------|-------------|
| `Administrators` | admin | Full system access |
| `Operators` | operator | CA and certificate management |
| `Auditors` | auditor | Read-only access with audit logs |

## Group Role Assignment

Groups assign a role to all their members. When a user belongs to a group, they inherit the group's role and its associated RBAC permissions:
- **Role** - The role assigned to all group members (admin / operator / auditor / viewer / custom)
- **Permissions** - Inherited from the assigned role (e.g., `read:certificates`, `write:certificates`)

## API Access

```bash
# List groups
curl -X GET "https://ucm:8443/api/v2/groups" \
  -H "Authorization: Bearer $TOKEN"

# Create group
curl -X POST "https://ucm:8443/api/v2/groups" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "DevOps", "description": "DevOps team"}'

# Get group members
curl -X GET "https://ucm:8443/api/v2/groups/{id}/members" \
  -H "Authorization: Bearer $TOKEN"

# Add user to group
curl -X POST "https://ucm:8443/api/v2/groups/{id}/members" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 123}'

# Remove user from group
curl -X DELETE "https://ucm:8443/api/v2/groups/{id}/members/{user_id}" \
  -H "Authorization: Bearer $TOKEN"

# Delete group
curl -X DELETE "https://ucm:8443/api/v2/groups/{id}" \
  -H "Authorization: Bearer $TOKEN"
```

## Best Practices

1. **Use descriptive names** - Make group purpose clear
2. **Document membership criteria** - Who should be in each group
3. **Regular audits** - Review group memberships periodically
4. **Principle of least privilege** - Only add necessary permissions

---

[← Back to Home](Home) | [User Management →](User-Management)
