# Easy Builder 3.0.5

Version 3.0.5 adds an Access tab to the authenticated editor. The tab guides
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
for source recovery, validation, and loopback session guidance.

## Editor repairs and verification

[Pull request 55](https://github.com/MCEnvision/ProgressiveStages/pull/55) is merged into `master`.
Rule edits preserve untouched selectors, nested conditions, exceptions and presentation settings.
Stage ownership stays separate from rule lifetime, classic edits retain their enforcement, weather
conditions use the accepted field, and schema 4 attributes are saved in the rules file. Unsupported
crafting combinations and destructive conversions are rejected before they replace working rules.
Runtime restrictions check the action selected in the editor. Editor responses also complete while
the Minecraft window is hidden.

The repair passed 424 Java tests, 154 editor tests and 119 required server GameTests. An earlier
development candidate passed an authenticated Brave create, configure, validate and apply journey.
That observation does not establish the complete final candidate browser and gameplay matrix.
The [verification record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/editor-repair/README.md)
separates artifact identities and observed results. The maintainer subsequently approved the
remaining acceptance in
[issue 56](https://github.com/MCEnvision/ProgressiveStages/issues/56). The issue is closed, and the
[completion record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/3.0.5-completion.md)
identifies the final published build.
