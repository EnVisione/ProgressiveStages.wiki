# Interaction locks

ProgressiveStages evaluates `item_on_block` and `block_right_click` rules on the server before an interaction continues. Selectors use the live registry holders, so `tag:c:armors`, `id:selling_bin:selling_bin`, `all:*`, and legacy `#c:armors` forms have their documented meaning. An `item_on_block` rule requires a nonempty held stack.

Operators can run `/stage debug interactions on <player>`, `/stage debug interactions status`, and `/stage debug interactions off`. Captures are permission level 3, server selected, default off, and bounded to 60 seconds, 200 decisions, 20 decisions per second, 256 queued records, and 128 KiB. Inspect only the path returned by status and retain a minimal sanitized excerpt. See the tracked [interaction lock guide](https://github.com/MCEnvision/ProgressiveStages/blob/master/docs/troubleshooting/interaction-locks/documentation.md) for recovery and privacy details.
