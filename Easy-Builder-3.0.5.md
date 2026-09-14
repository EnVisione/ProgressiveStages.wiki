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
`id:selling_bin:selling_bin` target. Whole block `all:*` rules also gate empty hand menu opens.
Selective item rules require a nonempty held stack, and the optional insertion pairing adds the
matching `item_into_inventory` rule for an already open menu.

Use the tracked [Easy Builder troubleshooting guide](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/troubleshooting/easy-builder.md)
for source recovery, validation, and loopback session guidance. The merged candidate was verified
through the packaged Brave editor with visible ownership, LuckPerms, command gate, and interaction
controls. No platform release was published.
