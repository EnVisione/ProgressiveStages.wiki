# Chat and game mode rules in 3.2.0

ProgressiveStages 3.2.0 adds stage rules for player chat, selected chat terms, and automatic grants based on game mode. This page describes the 3.2.0 development build in the [EnVisione repository](https://github.com/EnVisione/ProgressiveStages). It is not a CurseForge or Modrinth release guide. Install the same 3.2.0 build on the server and each client before testing these features.

The [3.2.0 technical documentation](https://github.com/EnVisione/ProgressiveStages/blob/77cfb6d21841d0f011368945d9d509594a76f0f0/DOCUMENTATION.md#chat-and-game-mode-rules) is the detailed reference for these fields.

## Set it up in the editor

1. Join as an operator with permission level 3 and run `/pstages editor` in Minecraft. The local editor opens in your browser.
2. On **Stages**, create a stage or select an existing one.
3. Open the stage's **Access** tab.
4. Under **Player chat access**, turn on **Require this stage for player chat** if players should be unable to send or see normal player messages until they own the stage.
5. To hide selected words or phrases instead, leave that toggle off and enter one term per line under **Obfuscate these terms until owned**. Leave the text field to save its draft value. Enter `Create`, not `§kCreate`.
6. Under **Game mode grants**, select any modes that should grant this stage. The editor makes the stage personal when a mode is selected.
7. Click **Apply changes**, review the changes, and confirm. This validates, reloads, and synchronizes the stage. Editing a field alone changes only the draft.

Use separate stages when you want both a full chat lock and visible masked terms. A player missing a chat lock stage sees no normal player messages, so there is no message in which to see the masked term. If several stages have **Require this stage for player chat** enabled, the player needs every one of them to use normal chat.

## Copyable stage examples

Add these sections to the relevant stage's existing `stage.toml`. Each example is a separate stage. Keep the other stage fields your pack already uses.

### Block player chat until a stage is owned

```toml
[stage]
id = "example:chat_access"
display_name = "Chat Access"
team_stage = false

[chat]
lock_access = true
```

Players without `example:chat_access` cannot send normal player chat, and clients with the 3.2.0 build hide incoming normal player chat. Commands and system messages remain available. Grant the stage through your existing progression route to allow chat.

### Obfuscate terms while chat remains available

```toml
[stage]
id = "example:create_knowledge"
display_name = "Create Knowledge"
team_stage = false

[chat]
mask_terms = ["Create", "Mechanical Press"]
```

A recipient missing `example:create_knowledge` sees matching whole words or phrases in normal player chat with obfuscated formatting. For example, `Create` matches in `Do you know Create?`, but not inside `Recreate`. Matching ignores case. A recipient who owns the stage sees the original text.

Terms are plain text. Each stage accepts up to 64 distinct terms, each at most 80 characters. Masking changes only the client's displayed message: the original signed text may still be present in server logs, reports, or other mods. Do not use this feature to conceal secrets or moderate chat. Other author supplied formatted text can use `&k` or `§k` for obfuscation and `&r` or `§r` to reset it.

### Allow chat while in a selected game mode

```toml
[stage]
id = "example:adventure_chat"
display_name = "Adventure Chat"
team_stage = false

[chat]
lock_access = true

[gamemode]
grant_in = ["adventure"]
```

The player receives the stage while in Adventure mode. Leaving that mode removes only the game mode grant. A grant from a command, quest, or another source still keeps the stage owned. `grant_in` accepts `survival`, `creative`, `adventure`, and `spectator`; more than one mode may be listed. Game mode grants require `team_stage = false` and cannot use server ownership. Required stages and slot rules still apply.

Creative mode bypasses chat restrictions by default through `enforcement.allow_creative_bypass = true` in `progressivestages.toml`. If you want a Creative mode chat rule to apply, set that existing option to `false` and reload the configuration before testing. This bypass also affects masked terms.

## Check the result

For a chat lock, test with a player who does not own the stage, then with one who does. For masking, have another player send a sentence containing the term and compare what an owner and a nonowner see. For a game mode grant, enter and leave the selected mode and check stage ownership. Remember that another grant source can keep the stage owned after the mode changes.

If you edit TOML directly, run `/progressivestages validate` and then `/progressivestages reload` as an operator with permission level 3. If a mask does not appear, check that the recipient has the matching 3.2.0 client, is missing the masking stage, can see player chat, and is not using Creative bypass.
