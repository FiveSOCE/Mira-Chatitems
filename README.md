# ValkyriaChatItems

Clickable view-only chat links for items, inventories, ender chests and backpacks.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraChatitems_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Chatitems/releases/download/dev-1.18.2/MiraChatitems_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaChatItems_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Chatitems/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaChatItems_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 46888649182](https://github.com/FiveSOCE/Valkyria-Chatitems/actions/runs/46888649182)), source `c3ce29822e7812c579233330f7235097700162c3`. Published JAR SHA-256: `623acee1ca8704d3717836136a02e48b965f28bce5f4ce1e4a1a80f9e379fef6`. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Chatitems/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Chatitems) · [All releases](https://github.com/FiveSOCE/Valkyria-Chatitems/releases)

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

## Modern installation

Fresh Valkyria data directory; no automatic legacy data import. Legacy Java integration contracts and permission nodes remain available during the coordinated rebrand. Never install both plugin JARs.
