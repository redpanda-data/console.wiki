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
### Permissions

The `permissions` property is an array of permissions where each item consists 4 subproperties (`resource`, `includes`, `excludes` and `allowedActions`) which we'll explain now:

#### Resource

Specifies the resource kind on which the permissions shall be applied. To date the following resources exist:

| Resource Name | Description |
|---|---|
| application | Kowl specific permissions |
| topics | Kafka topics |
| consumerGroups | Kafka consumer groups |
| cluster | Kafka cluster wide actions |

#### Includes

Includes is an array of strings where each string represents a "selector" on which the allowed actions shall be applied. The selector usually refers to the name of the given resource (e. g. Topic Name, Consumer Group ID, ...). If the string is escaped with `/` the string is interpreted as regex. Example:

```yaml
- resource: topics
  includes: 
    - "/finance-.*/" # Regex, matches all topic names which begin with "finance-"
    - "fin-agg" # Matches topic with the exact name "fin-agg"
  allowedActions: ["seeTopic"]
```

#### Excludes

Excludes work exactly like includes. They can be used to revert / exclude selectors which had been included. Example:

```yaml
- resource: topics
  includes: 
    - "/finance-.*/" # Regex, matches all topic names which begin with "finance-"
  excludes:
    - "finance-sensitive" # Exclude the topic "finance-sensitive", so that no permissions are applied on this topic
  allowedActions: ["seeTopic"]
```

#### Allowed Actions

The array `allowedActions` defines all actions which shall be granted for your permissions block. You can use granular actions such as `seeTopic` or primitive roles like `viewer`. Depending on the resource you can apply different actions. 
This is an overview of all actions by resource:

##### Resource: Application

`viewConfig` : Allows you to show Roles and resolved role bindings in an admin panel

##### Resource: Topics

`seeTopic` : See a topic in the topic overview list

`viewPartitions` : View partition details (watermarks, message count, partition IDs, ...)

`viewConfig` :  View Kafka topic configuration

`viewMessages` : View messages in a topic

`viewConsumers` : View all consumers which consume that topic

| Resource | Allowed Actions |
|---|---|
| application | `viewConfig` |
| topics |  |
| consumerGroups | Kafka consumer groups |
| cluster | Kafka cluster wide actions |

##### Primitive Actions

## Role Bindings

- Examples for all providers
- Reference config
