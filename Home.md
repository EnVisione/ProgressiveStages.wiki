# ProgressiveStages

ProgressiveStages is a NeoForge progression framework for Minecraft 1.21.1. This wiki is the navigation hub for users, pack developers, contributors, and maintainers.

## Start Here

* [Project README](https://github.com/EnVisione/ProgressiveStages/blob/master/README.md) provides the project overview, supported versions, installation guidance, and contributor entry points.
* [Documentation Index](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/README.md) links the user guides, release notes, and technical references.
* [Technical Documentation](https://github.com/EnVisione/ProgressiveStages/blob/master/DOCUMENTATION.md) is the canonical source for architecture, configuration, commands, networking, persistence, APIs, validation, and troubleshooting.
* [3.2.0 chat and game mode guide](Chat-and-Game-Mode-Rules-3.2.0) explains the new stage settings with editor steps and TOML examples.
* [3.1.0 Release Guide](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/release/3.1.0/documentation.md) explains the player guide, editor, structure rules, block overrides, and upgrade behavior.

The tracked repository documents are authoritative. Wiki pages summarize and organize them, and should link back to the exact tracked source whenever behavior or architecture is described.

## 3.2.0 development build

The 3.2.0 build shared for testing adds stage gated player chat, per recipient term obfuscation, and personal game mode grants. It is in the personal EnVisione repository for now. Install the same 3.2.0 build on the server and each client. Follow the [3.2.0 setup guide](Chat-and-Game-Mode-Rules-3.2.0) to configure these settings in the editor or TOML.

The [3.2.0 technical reference](https://github.com/EnVisione/ProgressiveStages/blob/77cfb6d21841d0f011368945d9d509594a76f0f0/DOCUMENTATION.md#chat-and-game-mode-rules) describes the development build. Check the file version on CurseForge or Modrinth when choosing a published release.

* [CurseForge](https://www.curseforge.com/minecraft/mc-mods/progressivestages)
* [Modrinth](https://modrinth.com/mod/progressivestages)
* [3.1.1 Release Guide](https://github.com/EnVisione/ProgressiveStages/blob/neoforge-1.21.1/3.1.1/docs/release/3.1.1/documentation.md)

## Planning and Delivery

* [Roadmap Project](https://github.com/orgs/MCEnvision/projects/5) tracks status, phase, priority, type, target version, effort, and risk.
* [Milestones](https://github.com/EnVisione/ProgressiveStages/milestones) represent plan phases and their exit criteria.
* [Issues](https://github.com/EnVisione/ProgressiveStages/issues) track actionable bugs, features, documentation work, and release tasks.
* [Pull Requests](https://github.com/EnVisione/ProgressiveStages/pulls) contain reviewable implementation changes and verification evidence.

## Quality and Releases

* [Actions](https://github.com/EnVisione/ProgressiveStages/actions) reports builds, tests, and automated checks.
* [Security and Quality](https://github.com/EnVisione/ProgressiveStages/security) reports dependency, secret, and code scanning results.
* [3.1.1 Release Guide](https://github.com/EnVisione/ProgressiveStages/blob/neoforge-1.21.1/3.1.1/docs/release/3.1.1/documentation.md) covers the source grant API and upgrade details.
* [CurseForge](https://www.curseforge.com/minecraft/mc-mods/progressivestages) and [Modrinth](https://modrinth.com/mod/progressivestages) provide all published mod files.
* [GitHub Releases](https://github.com/EnVisione/ProgressiveStages/releases) contains repository release artifacts and notes when available.

## Support

Search the [issue tracker](https://github.com/EnVisione/ProgressiveStages/issues) before reporting a problem. Include the exact mod version, NeoForge version, reproducible steps, relevant logs, installed integrations, and whether the failure occurs on a dedicated server, an integrated server, or both.


## Configuration guides

* [3.2.0 chat and game mode setup](Chat-and-Game-Mode-Rules-3.2.0)
* [Stage help, editor, and upgrade guide](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/release/3.1.0/documentation.md)
* [Structure rules and priorities](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/structures/rules/documentation.md)
* [Block overrides and stage guides](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/troubleshooting/documentation.md)
* [Bounded diagnostics](https://github.com/EnVisione/ProgressiveStages/blob/master/docs/testing/diagnostics/documentation.md)

## Earlier 3.0.5 guides

The editor and permission repairs in [pull request 55](https://github.com/EnVisione/ProgressiveStages/pull/55)
are included in 3.0.5 and later releases.

- [Interaction locks](Interaction-Locks)
- [Selling Bin interaction repair](Selling-Bin-Interaction-Repair)
- [Progression scopes and ownership](Progression-Scopes)
- [Progression ownership verification](Progression-Ownership-Verification)
- [LuckPerms bridge](LuckPerms-Bridge)
- [Easy Builder 3.0.5](Easy-Builder-3.0.5)
- [Tracked documentation](https://github.com/EnVisione/ProgressiveStages/tree/master/docs)
