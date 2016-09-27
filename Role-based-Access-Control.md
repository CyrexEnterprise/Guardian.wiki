## Roles and Permissions

The Guardian package provides REST API endpoints to view and manage Rolegroups and Roles.

## Permissions

The following table represents which permission is required to access a specific controller and action:

| Controller | Action | Permission | Description |
| ---------- | ------ | -----------| ----------- |
| Role | index | role:view | View roles |
| Rolegroup | index | rolegroup:view | View rolegroups |
|  | show | rolegroup:view | |
|  | update | rolegroup:write | Manage rolegroups |
|  | store | rolegroup:write | |
|  | destroy | rolegroup:delete | Delete rolegroups |
