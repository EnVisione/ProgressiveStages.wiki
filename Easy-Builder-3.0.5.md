# Easy Builder 3.0.5

The 3.0.5 development candidate adds an Access tab to the authenticated editor. The tab guides
ownership, optional LuckPerms mappings, command gates, and direct interactions while retaining the
existing source and review workflow.

## Ownership

Choose inherited, personal, team, or server ownership. Personal stages use `team_stage = false`,
team stages use `team_stage = true`, inherited stages omit both overrides, and server stages use
`scope = "server"`. Counter scope remains independent.

## LuckPerms and commands

Inbound mappings accept groups, Boolean permissions, all or any matching, and nested contexts.
Choose synchronized retention to remove access when the qualifying rank is lost, or permanent
retention to keep the attributed stage. Outbound mappings contribute only owned transient groups or
permission nodes. Command gates match actual literal paths and can include descendants while native
permissions remain required.

## Direct interactions

The interaction builder covers item on block, block right click, item on entity, and item into
inventory definitions. Selling Bin presets use `tag:c:armors` or `all:*` with the exact
`id:selling_bin:selling_bin` target.

Use the tracked [Easy Builder troubleshooting guide](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/troubleshooting/easy-builder.md)
for source recovery, validation, and loopback session guidance. The candidate is merged and tagged
for verification, with no platform release published.
