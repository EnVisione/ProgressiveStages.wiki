# ProgressiveStages

ProgressiveStages is a NeoForge progression framework for Minecraft 1.21.1. This wiki is the navigation hub for users, pack developers, contributors, and maintainers.

## Start Here

* [Project README](https://github.com/MCEnvision/ProgressiveStages/blob/master/README.md) provides the project overview, supported versions, installation guidance, and contributor entry points.
* [Documentation Index](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/README.md) links the user guides, release notes, and technical references.
* [Technical Documentation](https://github.com/MCEnvision/ProgressiveStages/blob/master/DOCUMENTATION.md) is the canonical source for architecture, configuration, commands, networking, persistence, APIs, validation, and troubleshooting.
* [3.0.4 Release Record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/release/3.0.4.md) records the published files, checksums, validation, compatibility, and follow-up correction.

The tracked repository documents are authoritative. Wiki pages summarize and organize them, and should link back to the exact tracked source whenever behavior or architecture is described.

## Current Release

ProgressiveStages 3.0.4-fix is the current stable release for Minecraft 1.21.1 on NeoForge. It includes the complete 3.0.4 authoring and reliability update and fixes survival armor-slot placement when no matching inventory insertion rule applies. Configured `item_into_inventory` rules remain enforced.

* [CurseForge file 8810275](https://www.curseforge.com/minecraft/mc-mods/progressivestages/files/8810275)
* [Modrinth version FWSVEj4J](https://modrinth.com/mod/progressivestages/version/FWSVEj4J)
* [Signed source tag v3.0.4-fix](https://github.com/MCEnvision/ProgressiveStages/tree/v3.0.4-fix)

Independent downloads from CurseForge and Modrinth are byte-identical. Their SHA-256 is `8fb519f53f3d3db6c2160577c479b0b55263ec8c3e63331807ce80878e1e541d`. The complete SHA-512 and release evidence are in the tracked release record.

## Planning and Delivery

* [Roadmap Project](https://github.com/orgs/MCEnvision/projects/5) tracks status, phase, priority, type, target version, effort, and risk.
* [Milestones](https://github.com/MCEnvision/ProgressiveStages/milestones) represent plan phases and their exit criteria.
* [Issues](https://github.com/MCEnvision/ProgressiveStages/issues) track actionable bugs, features, documentation work, and release tasks.
* [Pull Requests](https://github.com/MCEnvision/ProgressiveStages/pulls) contain reviewable implementation changes and verification evidence.

## Quality and Releases

* [Actions](https://github.com/MCEnvision/ProgressiveStages/actions) reports builds, tests, and automated checks.
* [Security and Quality](https://github.com/MCEnvision/ProgressiveStages/security) reports dependency, secret, and code scanning results.
* [3.0.4 Release Record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/release/3.0.4.md) describes the current release and its verification.
* [CurseForge](https://www.curseforge.com/minecraft/mc-mods/progressivestages) and [Modrinth](https://modrinth.com/mod/progressivestages) provide all published mod files.
* [GitHub Releases](https://github.com/MCEnvision/ProgressiveStages/releases) contains repository release artifacts and notes when available.

## Support

Search the [issue tracker](https://github.com/MCEnvision/ProgressiveStages/issues) before reporting a problem. Include the exact mod version, NeoForge version, reproducible steps, relevant logs, installed integrations, and whether the failure occurs on a dedicated server, an integrated server, or both.


## Current 3.0.5 development

The editor and permission repairs in [pull request 55](https://github.com/MCEnvision/ProgressiveStages/pull/55)
are merged into `master`. Remaining final browser, gameplay, permission and multiplayer verification
is consolidated in [issue 56](https://github.com/MCEnvision/ProgressiveStages/issues/56). This tracking
change does not mark those checks as passed.

- [Interaction locks](Interaction-Locks)
- [Selling Bin interaction repair](Selling-Bin-Interaction-Repair)
- [Progression scopes and ownership](Progression-Scopes)
- [Progression ownership verification](Progression-Ownership-Verification)
- [LuckPerms bridge](LuckPerms-Bridge)
- [Easy Builder 3.0.5](Easy-Builder-3.0.5)
- [3.0.5 acceptance record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/3.0.5-acceptance.md)
- [Editor and permission repair verification](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/editor-repair/README.md)
- [Tracked documentation](https://github.com/MCEnvision/ProgressiveStages/tree/master/docs)
