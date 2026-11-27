# Chat Moderation

Since `1.6.7` all chat filters (banned words, caps, advertising and spam) live in their own file, `plugins/nonchat/moderation.yml`, and share one strike system. Repeated violations can lead to heavier sanctions, for example a warning first, then a kick, then a ban.

Upgrading from `1.6.6` or older? Your old filter settings are moved here automatically. See [Upgrading from 1.6.6](#-upgrading-from-166).

## 🎯 Overview

Moderation checks every message a player sends in:
- public chat (all channels, including staff chat)
- private messages (`/msg`, `/reply`)
- `/me` (since `1.6.7`)

Messages sent from the console are never checked.

When a message breaks a rule:
1. The player gets a **strike** for that kind of violation
2. The heaviest **sanction tier** the player has reached runs its actions (staff notification, console commands)
3. The player gets a warning
4. The violation is logged to the console, if `console-notify` is on
5. The message is blocked, unless the rule has `block: false`

The rules are checked in this order: `banned-words`, `caps`, `spam` (`repetitive`, `similar`, `flood`), `advertising`. The first rule that blocks the message stops the check. A rule with `block: false` only reports, so the next rules still check the message.

## 📁 Files

| File | Purpose |
|------|---------|
| `plugins/nonchat/moderation.yml` | All moderation rules and sanction tiers |
| `plugins/nonchat/strikes.yml` | Strikes of each player, kept across restarts. Managed by the plugin |

`/nonchat reload` reloads `moderation.yml`. Changes apply to the next message, no restart is needed.

When the plugin updates, missing options are added to `moderation.yml` and your values are kept, like in `config.yml`. A copy of the old file is saved in `plugins/nonchat/backups/` first.

If `moderation.yml` has a YAML error, the file is not changed and an error is printed in the console. On `/nonchat reload` the last working settings stay active. On server start there are no working settings yet, so the **default rules** from the plugin are used until you fix the file. The defaults include `ban %player_name% advertising` for advertising, so fix a broken file quickly.

## 🔨 Strikes and Sanction Tiers

Every rule has a list of `tiers`. A tier says what happens once a player has collected enough strikes of that kind:

```yaml
tiers:
  - strikes: 1            # Violations needed for this tier
    expire: 10m           # Time without violations before progression resets
    message: "&ePlease follow the chat rules!"   # Optional warning for this tier
    actions: [warn]
  - strikes: 3
    expire: 1h
    message: "&cYou have been kicked for repeated violations."
    actions: ["kick %player_name%"]
  - strikes: 5
    expire: 24h
    actions: ["ban %player_name%"]
```

| Option | Type | Description |
|--------|------|-------------|
| `strikes` | number | How many violations of this kind are needed. Must be `1` or more |
| `expire` | duration | How long the player has to stay clean before their strikes of this kind are reset. A number and a unit: `s`, `m`, `h` or `d` (`30s`, `10m`, `1h`, `7d`). Combined values like `1h30m` are not supported |
| `message` | string | Optional. Replaces the rule's `message` for this tier. Left out: the rule's `message` is used. `""`: no warning |
| `actions` | list | What to run: `notify-staff` and/or console commands. `warn` is always implied and can be left out |

A tier with an invalid `strikes` or `expire` is skipped, and a warning is printed in the console.

### How progression works

With the tiers above:

| Violation | Strikes | Tier that runs | Strikes reset after |
|-----------|---------|----------------|---------------------|
| 1st | 1 | `strikes: 1` (warning) | 10 minutes without violations |
| 2nd | 2 | `strikes: 1` again | 10 minutes |
| 3rd | 3 | `strikes: 3` (kick) | 1 hour |
| 4th | 4 | `strikes: 3` again | 1 hour |
| 5th | 5 | `strikes: 5` (ban) | 24 hours |
| 6th and later | 5 | `strikes: 5` again | 24 hours |

- Only the **heaviest** tier the player has reached runs, not all of them
- The reached tier runs again on every violation until the next tier is reached
- Every violation restarts the reset timer, using the `expire` of the tier that was reached. Before the first tier is reached, the `expire` of the lowest tier is used
- When a full `expire` passes without a violation of that kind, all strikes of that kind are removed and progression starts over
- Strikes are capped at the highest tier, so the top tier simply repeats
- If the lowest tier needs more than 1 strike, the first violations only send the warning

### Kinds of violations

Each kind has its own strikes, tiers and timer:

| Kind | Rule in `moderation.yml` |
|------|---------------------------|
| Banned words | `banned-words` |
| Caps | `caps` |
| Advertising | `advertising` |
| Repeated messages | `spam.repetitive` |
| Similar messages | `spam.similar` |
| Flood | `spam.flood` |

For example, strikes for caps never move a player closer to the advertising ban.

### Strike storage

Strikes are saved in `plugins/nonchat/strikes.yml` in the background and on shutdown, so they survive restarts. Expired strikes are removed automatically.

- There is no command to view or clear strikes. To reset a player, stop the server and remove their UUID from `strikes.yml`, or delete the file to reset everyone. Changes made while the server is running are overwritten
- After `/nonchat reload`, strikes above the new highest tier are dropped. A rule without tiers loses all its strikes
- If `strikes.yml` can't be read, it is renamed to `strikes.yml.unreadable-<random id>` and the plugin starts without strikes

### Rules without tiers

`tiers: []` (or no `tiers` key) means no strikes are given for that rule. The message is still blocked (unless `block: false`), the player still gets the warning and `console-notify` still works. `notify-staff` is a tier action, so staff are **not** notified without a tier. To notify staff on every violation, use one tier with `strikes: 1` and `actions: [notify-staff]`, like the defaults do.

## 🧩 Shared Rule Options

Every rule (`banned-words`, `caps`, `advertising`, and each of `spam.repetitive`, `spam.similar`, `spam.flood`) has these options:

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | boolean | Turn the rule on or off |
| `block` | boolean | `true`: the message is not sent. `false`: the violation is only reported (warning, strike, tiers) and the message is sent |
| `message` | string | Warning sent to the player. `""` sends no warning |
| `notify-message` | string | Text of the `notify-staff` action and of the console log |
| `console-notify` | boolean | Log every violation to the console with `notify-message`. Works on its own, independently of tiers and `notify-staff` |
| `tiers` | list | Sanction tiers, see [above](#-strikes-and-sanction-tiers) |

### Actions

| Action | What it does |
|--------|--------------|
| `notify-staff` | Sends `notify-message` to online players with the rule's notify permission. Operators always receive it |
| `warn` | Nothing extra. The warning is always sent, so this is only for readability |
| anything else | Run as a console command, e.g. `mute %player_name% 10m`. A leading `/` is removed |

`block` is not an action any more. It is the rule's `block` option.

### Placeholders

| Where | Supported |
|-------|-----------|
| `message`, tier `message`, `notify-message` | PlaceholderAPI placeholders of the player (`%player_name%`, `%player_uuid%`, ...) and `{message}` / `%message%` (the flagged message). Caps messages also support `{percentage}` (the allowed maximum) |
| Commands in `actions` | PlaceholderAPI placeholders of the player (`%player_name%`, `%player_uuid%`, ...) |

- The flagged message is inserted as plain text. Colors or MiniMessage tags the player typed are not applied, so the player can't add click events to staff notifications
- The chat message is **never** put into commands, so players can't inject commands through chat
- `{player}` is **not** replaced since `1.6.7`. Use `%player_name%`. It needs the PlaceholderAPI `Player` expansion (`/papi ecloud download Player`)
- `"@language"` is not supported in `moderation.yml`. Write the text directly

Templates support the same colors as the rest of the plugin: `&` codes, `&#RRGGBB` HEX and MiniMessage.

### Permissions

| Rule | Bypass permission | Notify permission |
|------|-------------------|-------------------|
| `banned-words` | `nonchat.antiblockedwords` | `nonchat.wordblocker.notify` |
| `caps` | `nonchat.caps.bypass` | `nonchat.caps.notify` |
| `advertising` | `nonchat.ad.bypass` | `nonchat.ad.notify` |
| `spam.*` | `nonchat.spam.bypass` | `nonchat.spam.notify` |

A player with the bypass permission is not checked by that rule and gets no strikes for it. `nonchat.caps.bypass` is not declared in `plugin.yml`, so it isn't part of `nonchat.*`. Grant it directly if needed. See [Commands & Permissions](Commands).

## 🚫 Banned Words

```yaml
banned-words:
  enabled: true
  block: true
  words:
    - "spam"
    - "badword"
    - "anotherbadword"
    - "плохой"
  whole-words: false
  exceptions: []
  patterns:
    - '.*\btest\b.*'
    - '.*\d{4,}.*'
  message: "&#ff0000You are not allowed to use this word!"
  notify-message: "&#FFAFFB[nonchat] &f%player_name% sent banned words: &#ff0000{message}"
  console-notify: true
  tiers:
    - strikes: 1
      expire: 30m
      actions:
        - notify-staff
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `words` | list | Words that are blocked (case-insensitive) | |
| `whole-words` | boolean | `true`: words match only as whole words (`ass` won't match `class`). `false`: they match anywhere inside a word | `false` |
| `exceptions` | list | Words that are always allowed, e.g. `class` when `ass` is banned. Matched as part of a word, case-insensitive. Apply to `words` only, not to `patterns` | `[]` |
| `patterns` | list | Regex patterns that match the whole message (case-insensitive) | |

## 🔠 Caps

```yaml
caps:
  enabled: true
  block: true
  max-caps-percentage: 70
  min-length: 4
  message: "&#ff0000Too many capital letters! Maximum allowed: {percentage}%"
  notify-message: "&c%player_name% used excessive caps: {message}"
  console-notify: false
  tiers:
    - strikes: 1
      expire: 30m
      actions: []
```

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `max-caps-percentage` | number | Maximum percentage of capital letters | `70` |
| `min-length` | number | Shorter messages are not checked | `4` |

Player mentions and color codes are not counted. The default tier has no actions, so it only counts strikes. Add `notify-staff` or a command to it as needed.

## 📢 Advertising

```yaml
advertising:
  enabled: true
  block: true
  sensitivity: 0.7
  whitelisted-urls:
    - "discord.gg/NAWsxe3J3R"
  update-tld-list: true
  tld-list-url: "https://data.iana.org/TLD/tlds-alpha-by-domain.txt"
  message: "&#ff0000You are not allowed to use this word!"
  notify-message: "&#FFAFFB[nonchat] &f%player_name% posted advertisement: &#ff0000{message}"
  console-notify: true
  tiers:
    - strikes: 1
      expire: 30m
      actions:
        - notify-staff
        - "ban %player_name% advertising"
```

> The default tier **bans** on the first advertisement. Change or remove the `ban` command if that is too strict for your server.

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `sensitivity` | number | How strict detection is, see the table below | `0.7` |
| `whitelisted-urls` | list | Allowed domains and links, see below | |
| `update-tld-list` | boolean | Download a fresh list of domain endings (`.com`, `.net`, ...) on startup and on `/nonchat reload` | `true` |
| `tld-list-url` | string | Where to download it from. Any copy of the official IANA `tlds-alpha-by-domain.txt` works | IANA |

**Sensitivity levels:**

| Value | What is detected |
|-------|------------------|
| `0.0`-`0.24` | Only links with `http://` / `https://` |
| `0.25`-`0.49` | Also bare domains (`play.example.net`) and IP addresses |
| `0.5`+ | Also common advertising phrases |

Version numbers like `1.21.6` are not treated as IP addresses or domains. Mentions of online players are ignored.

**Whitelist rules:**
- `example.com` allows the domain **and all its subdomains** (`mc.example.com`)
- `*.example.com` allows only subdomains
- A link with a path (`discord.gg/NAWsxe3J3R`) allows only that exact link

**Domain list:** the download runs in the background and never slows chat down. Until it finishes, or if it fails, the list built into the plugin is used, so the filter also works offline. Set `update-tld-list: false` to never connect to the network.

## 🔁 Spam

```yaml
spam:
  enabled: true

  # The exact same message sent several times
  repetitive:
    enabled: true
    block: true
    threshold: 3
    time-window: 10
    message: "&cPlease do not send the same message repeatedly!"
    notify-message: "&#FFAFFB[nonchat] &f%player_name% detected repetitive spam: &#ff0000{message}"
    console-notify: true
    tiers:
      - strikes: 1
        expire: 30m
        actions:
          - notify-staff

  # Variations of the same content
  similar:
    enabled: true
    block: true
    threshold: 0.85
    time-window: 30
    message: "&cPlease do not send similar messages repeatedly!"
    notify-message: "&#FFAFFB[nonchat] &f%player_name% detected similar spam: &#ff0000{message}"
    console-notify: true
    tiers:
      - strikes: 1
        expire: 30m
        actions:
          - notify-staff

  # Too many messages in a short time
  flood:
    enabled: true
    block: true
    max-messages: 5
    time-window: 5
    message: "&cYou are sending messages too quickly! Please slow down."
    notify-message: "&#FFAFFB[nonchat] &f%player_name% detected flood spam: &#ff0000{message}"
    console-notify: true
    tiers:
      - strikes: 1
        expire: 30m
        actions:
          - notify-staff
```

| Option | Type | Description |
|--------|------|-------------|
| `spam.enabled` | boolean | Turn all three spam checks on or off |
| `repetitive.threshold` | number | Max identical messages within `time-window` seconds |
| `similar.threshold` | number | How similar messages must be to count (`0.0`-`1.0`, higher = closer match). `0.80`-`0.90` is strict, `0.70`-`0.80` moderate |
| `flood.max-messages` | number | Max messages within `time-window` seconds |
| `time-window` | number | Time window in seconds, per check |

Each check also has the [shared rule options](#-shared-rule-options) and its own tiers. The `similar` check ignores mentions and formatting when it compares messages.

## 🧪 Examples

### Warn, then mute, then ban for advertising

```yaml
advertising:
  enabled: true
  block: true
  message: "&cAdvertising is not allowed!"
  notify-message: "&#FFAFFB[nonchat] &f%player_name% posted advertisement: &#ff0000{message}"
  tiers:
    - strikes: 1
      expire: 1h
      actions: [notify-staff]
    - strikes: 2
      expire: 1d
      message: "&cYou have been muted for advertising."
      actions: [notify-staff, "mute %player_name% 1h advertising"]
    - strikes: 3
      expire: 7d
      message: ""
      actions: [notify-staff, "ban %player_name% advertising"]
```

The mute and ban commands come from your punishment plugin. nonchat only runs them as the console.

### Report caps without blocking

```yaml
caps:
  enabled: true
  block: false
  message: "&ePlease don't write in caps."
  tiers:
    - strikes: 1
      expire: 30m
      actions: [notify-staff]
```

### Kick for flooding after three violations

```yaml
spam:
  flood:
    enabled: true
    block: true
    max-messages: 5
    time-window: 5
    tiers:
      - strikes: 1
        expire: 5m
        actions: []
      - strikes: 3
        expire: 30m
        message: "&cYou were kicked for flooding the chat."
        actions: ["kick %player_name% Flooding"]
```

## 🔄 Upgrading from 1.6.6

On the first start of `1.6.7`, if there is no `moderation.yml` yet and `config.yml` still has the old `banned-words`, `caps-filter`, `anti-ad` or `anti-spam` sections:

1. `moderation.yml` is created with your old values and the comments of the default file
2. Your `config.yml` is copied to `plugins/nonchat/config.yml.pre-moderation.bak`
3. The old sections are removed from `config.yml`. The rest of the file and its comments stay as they were

The console shows `Moved [banned-words, caps-filter, anti-ad, anti-spam] from config.yml to moderation.yml`.

| Old (`config.yml`) | New (`moderation.yml`) |
|--------------------|------------------------|
| `banned-words` | `banned-words` |
| `caps-filter` | `caps` |
| `anti-ad` | `advertising` |
| `anti-spam` | `spam` |
| `block` in `actions` | `block: true` |
| other `actions` | one tier: `strikes: 1`, `expire: 30m`, the same actions |
| `"@language"` or no value | the text from your current language file |

Each old filter keeps the same behavior: every violation runs the old actions, as before. Settings from `1.6.5` and older (no `actions`, `anti-ad.staff-notify`, `anti-ad.punish-command`, shared `anti-spam.console-notify`) are converted too. Filters without `actions` keep blocking.

**Check after the upgrade:**
- Replace `{player}` with `%player_name%` in `notify-message` and in commands. `{player}` is no longer replaced. The old language texts (`banned-words-detected`, `spam-detected-*`) and the old caps `notify-message` default use `{player}`, so a migrated file usually has it
- Consider adding more tiers. The migrated single tier works like the old filter, without escalation

If the move fails, a warning is printed, the default `moderation.yml` is created and `config.yml` is not changed. Copy your settings over by hand. The old sections in `config.yml` are no longer read.

## 🐞 Debugging

Set `debug: true` in `config.yml` and run `/nonchat reload`. The console then shows a `[Moderation]` line for every violation, strike, reached tier, executed action, sent warning, and message allowed by `block: false`. With the debugger running, the same lines go to the debug log.

See also [Troubleshooting](Troubleshooting) for common moderation problems.
