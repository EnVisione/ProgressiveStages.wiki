# Selling Bin interaction repair

The 3.0.5 repair makes generic interaction selectors holder aware and shares one immutable server decision across cancellation, feedback, and diagnostics. It has no Selling Bin dependency or special case.

The merged candidate uses Minecraft 1.21.1, NeoForge 21.1.248 and Java 21. The reviewed Selling Bin artifact is `1.6-NEOFORGE-1.21.1` with SHA 256 `025c96f5cf1ab531e75d11ef9ed655fe64878dd4228d73b26c419b688e3abf7d`. The ProgressiveStages source is merged through pull request 49 as merge commit `29ce379dba9c80ced099876ebdef9c6f40c101bd`, with the reviewed source fix in commit `6b5a2ba9a54005b4d9825f7ae7cbbcd55fe0207c` and candidate JAR SHA 256 `5e0b9d950bdc7a496506192299b61887bddd2639b7aacde0eca8431e51bc8468`.

Whole block `all:*` rules now gate empty hand menu opens. Selective item rules require a nonempty held stack, and paired `item_into_inventory` rules stop denied items entering an already open menu. Direct block targets take precedence over the reflected menu fallback, ambiguous block candidates are ignored, and player inventory slots are never classified as the opened block. The pinned GameTest suite passed all 97 required tests. No release was published.
