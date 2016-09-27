The Guardian package provides REST API endpoints to view and manage Rolegroups and Roles.

The endpoints are all protected by this package's very own RBAC system. The requests have to be performe through an [oauth2-stack](https://github.com/Cloudoki/Oauth2-stack) user and this user needs to have a rolegroup that has the permissions described [here](role-based-access-control).

#### List roles

This will list all roles (permissions) which includes the permissions provided by this package itself ([see wiki](role-based-access-control)) and the roles that might have been created by the user's base application.

* `GET /guardian/roles`

#### List rolegroups

List all existing Rolegroups.

* `GET /guardian/rolegroups`

#### Get a rolegroup

Fetches an individual rolegroup with associated roles.

* `GET /guardian/rolegroups/:id`

#### Create a rolegroup

Create a new rolegroup with name and certain roles.

* `POST /guardian/rolegroups`

#### Update a rolegroup

Update an existing rolegroup with name and certain roles.

* `PATCH /guardian/rolegroups/:id`

#### Remove a rolegroup

Remove an existing rolegroup.

* `DELETE /guardian/rolegroups/:id`