In Kowl Business we use Role-based access control (RBAC) to regulate what a user is allowed to do. This section describes the RBAC concepts, how you can create Roles and RoleBindings and how you can debug someone elses permissions.

## Roles

A Role defines a set of allowed permissions. Permissions are purely additive (there are no "deny" rules). Roles can then be bound to one or more users (see [Role Bindings](#role-bindings)).

Roles must be defined in it's own YAML file. Each role requires a name and a set of permissions which belong to it:

```yaml
roles:
  - name: developer
    permissions:
      - resource: consumerGroups
        includes: ["/.*/"]
        excludes: []
        allowedActions: ["admin"]
```

The permissions has 4 properties (`resource`, `includes`, `excludes` and `allowedActions`) which we'll explain now:

##### Resource

##### Includes

##### Excludes

##### Allowed Actions


- Optional regex for includes and excludes
- Examples
- Reference config

## Role Bindings

- Examples for all providers
- Reference config
