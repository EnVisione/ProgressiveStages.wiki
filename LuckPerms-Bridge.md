# LuckPerms bridge

ProgressiveStages can use LuckPerms groups and Boolean permissions as stage conditions. A stage can also project a group or permission back to LuckPerms while the stage is active. The integration is optional and stays dormant when LuckPerms is absent.

## Stage configuration

Add the optional tables to a stage file.

```toml
[luckperms]
enabled = true
inbound_mode = "synchronized"

[[luckperms.inbound]]
id = "chef_rank"
groups = ["chef"]
permissions = ["professions.chef"]
match = "any"

[[luckperms.outbound]]
id = "home_permission"
kind = "permission"
value = "neoessentials.teleport.home.set"

[[command_permissions]]
id = "home_gate"
path = "sethome"
descendants = true
```

Inbound matching accepts `all` or `any`. Context tables use an AND between keys and an OR between values for each key. The reserved bridge context is rejected. A synchronized inbound source is removed when its qualifying rank or permission is lost. A permanent source keeps the stage after that loss. Independently earned stages remain in both modes.

Outbound mappings affect only the transient contribution created by ProgressiveStages. Existing administrative nodes and independent membership remain unchanged. Missing providers and groups leave the mapping dormant and retry during reconciliation.

## Command gates

`command_permissions` evaluates the actual parsed command path before execution. A descendant rule covers the literal subtree. A non descendant rule covers the configured literal and its argument values. Aliases and namespaced literals use their dispatcher binding. Native command permission checks still run, so a stage gate cannot grant operator authority.

## Diagnostics and recovery

Use the bounded permissions capture when diagnosing a provider or stage mapping.

```text
/stage debug permissions on <player>
/stage debug permissions status
/stage debug permissions off
```

Provider absence, a missing group, or a failed reload leaves the last valid stage state and source configuration intact. Captures contain bounded state and redact sensitive values. Do not share permission trees, credentials, private addresses, whole inventories, or complete TOML files.

See the tracked [LuckPerms troubleshooting guide](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/troubleshooting/luckperms/documentation.md) for configuration, recovery, and current limits.

## Current integration verification

The repairs merged in [pull request 55](https://github.com/MCEnvision/ProgressiveStages/pull/55) keep
published permissions valid when an unrelated player changes a personal stage or permission.
Native context changes reconcile the affected player without repeatedly responding to the bridge's
own context notifications.

These repairs are included in 3.0.5 and later releases. For current configuration and provider
failure recovery, use the [LuckPerms troubleshooting guide](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/troubleshooting/luckperms/documentation.md).
