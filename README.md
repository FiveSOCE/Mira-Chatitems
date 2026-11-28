# MiraChatItems

Clickable view-only chat links for items, inventories, ender chests and backpacks.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraChatitems_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Mira-Chatitems/releases/download/dev-1.18.2/MiraChatitems_1.18.2.jar) |
| **Paper 1.21.11–26.2** | Java 21 baseline; Paper 26.2 may require Java 25 | Not yet published | [Check releases](https://github.com/FiveSOCE/Mira-Chatitems/releases) |

**Build status:** Version-specific direct links are provided where published. A GitHub Actions or Releases link means the corresponding versioned JAR has not been verified. Compilation alone does not establish in-game compatibility; intermediate versions 1.19–1.21.10 remain unverified unless specifically documented.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Mira-Chatitems/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Mira-Chatitems) · [All releases](https://github.com/FiveSOCE/Mira-Chatitems/releases)

## Player usage

Use these tokens in normal chat:

- `[item]` - held item
- `[inv]` or `[inventory]` - inventory snapshot
- `[echest]` or `[enderchest]` - ender chest snapshot
- `[backpack]` - active worn MiraBackpack snapshot

Links are temporary and open read-only inventories. Snapshot lifetime is configurable in `config.yml`.

Requires MiraCore. MiraBackpacks is optional.

Release: https://github.com/FiveSOCE/Mira-ChatItems/releases/tag/v0.1.0
SHA-256: `f77969a61d1b02d235c35c8b41e79b3f9f44e7d882a68777d758d823523df195`

## Dependencies and installation

- **Required:** MiraCore; matching Paper version and Java runtime.
- **Optional integrations:** MiraBackpacks, Essentials, EssentialsChat.
- Back up plugin data, remove old JARs, and restart after installing the appropriate release.

## Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `mirachatitems.use` | true | Plugin permission |

## Commands

| Command | Purpose |
| --- | --- |
| `/chatitem` | View MiraChatItems links and usage. |
