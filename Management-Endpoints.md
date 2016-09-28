The Guardian package provides REST API endpoints to view and manage Rolegroups and Roles.

The endpoints are all protected by this package's very own RBAC system. The requests have to be performe through an [oauth2-stack](https://github.com/Cloudoki/Oauth2-stack) user and this user needs to have a rolegroup that has the permissions described [here](role-based-access-control).

### List roles

This will list all roles (permissions) which includes the permissions provided by this package itself ([see wiki](role-based-access-control)) and the roles that might have been created by the user's base application.

* `GET /guardian/roles`

Response payload:

```
[
  {
    "id": 1,
    "slug": "rolegroup:view",
    "description": "View rolegroups"
  },
  {
    "id": 2,
    "slug": "rolegroup:manage",
    "description": "Manage rolegroups"
  },
  // ...
]
```

### List rolegroups

List all existing Rolegroups.

* `GET /guardian/rolegroups`

The list can optionally be filtered by providing one of the following query parameters:

* `ids`: A list of specific rolegroup ids. Example: `ids=1,2,3`
* `q`: A search query. Example: `q=some%20text`

Response payload:

```
[
  {
    "id": 1,
    "name": "Some Rolegroup",
    "description": "Some Rolegroup Description",
    "roles": [
      {
        "id": 1,
        "slug": "rolegroup:view"
      },
      {
        "id": 2,
        "slug": "rolegroup:manage"
      },
      // ...
    ]
  },
  // ...
]
```

### Get a rolegroup

Fetches an individual rolegroup with associated roles.

* `GET /guardian/rolegroups/:id`

Response payload:

```
{
  "id": 1,
  "name": "Some Rolegroup",
  "description": "Some Rolegroup Description",
  "roles": [
    {
      "id": 1,
      "slug": "rolegroup:view"
    },
    {
      "id": 2,
      "slug": "rolegroup:manage"
    },
    // ...
  ]
}
```

### Create a rolegroup

Create a new rolegroup with name and certain roles.

* `POST /guardian/rolegroups`

Request payload:

```
{
  "name": "Some Rolegroup",
  "description": "Some Rolegroup Description",
  "roles": [1, 2, 3]
}
```

### Update a rolegroup

Update an existing rolegroup with name and certain roles.

* `PATCH /guardian/rolegroups/:id`

```
{
  "name": "Some Updated Rolegroup",
  "description": "Some Updated Rolegroup Description",
  "roles": [2, 3, 4]
}
```

### Remove a rolegroup

Remove an existing rolegroup.

* `DELETE /guardian/rolegroups/:id`