# Selling Bin interaction repair

The 3.0.5 repair makes generic interaction selectors holder aware and shares one immutable server decision across cancellation, feedback, and diagnostics. It has no Selling Bin dependency or special case.

The earlier merged candidate used Minecraft 1.21.1, NeoForge 21.1.248 and Java 21. The reviewed Selling Bin artifact is `1.6-NEOFORGE-1.21.1` with SHA 256 `025c96f5cf1ab531e75d11ef9ed655fe64878dd4228d73b26c419b688e3abf7d`. The ProgressiveStages source is merged through pull request 49 as merge commit `29ce379dba9c80ced099876ebdef9c6f40c101bd`, with the reviewed source fix in commit `6b5a2ba9a54005b4d9825f7ae7cbbcd55fe0207c`. The clean candidate JAR has SHA 256 `339fbfda37c56d141e7cfbb5cbeee6d1ef520cc9bf1c131fe7e7677d045318aa`, SHA 512 `33c6cb3572d147db1920c36a98499fa1cedd7519f7e2e27e5daa506ab9df756365189eb61fcfb48ac927d46ee403854c858c941e44fa6a86af148d352fdb83d6`, and manifest `Build-Dirty: false` bound to the source fix.

Whole block `all:*` rules now gate empty hand menu opens. Selective item rules require a nonempty held stack, and paired `item_into_inventory` rules stop denied items entering an already open menu. Direct block targets take precedence over the reflected menu fallback, ambiguous block candidates are ignored, and player inventory slots are never classified as the opened block. That candidate passed all 97 required GameTests before the subsequent repairs and release.

## Subsequent editor and permission repairs

The artifact above records the earlier interaction repair. [Pull request 55](https://github.com/MCEnvision/ProgressiveStages/pull/55)
adds the editor and permission corrections, merged as `265c6a00d0987213106f08adcaf0e3dd643141fe`.
Its [verification record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/editor-repair/README.md)
identifies the newer testing JAR and the separate development candidate used for authenticated
gameplay observations.

With automatic selling enabled, unrestricted carrots sold successfully. Bread sold after a rank
granted the required stage, then stayed in the player's inventory without increasing sale progress
after synchronized rank loss. Empty hand menu access remained available under the selective rule.
The maintainer approved the remaining interaction and multiplayer acceptance in
[issue 56](https://github.com/MCEnvision/ProgressiveStages/issues/56), which is now closed. The
[completion record](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/verification/3.0.5-completion.md)
identifies the published artifact and preserves the boundaries of the historical observations.
