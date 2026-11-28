# MiraChatItems

Clickable view-only chat links for items, inventories, ender chests and backpacks.

The sections below cover version-specific downloads, dependencies, commands, permissions and plugin features for the Mira server ecosystem.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraChatitems_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Mira-Chatitems/releases/download/dev-1.18.2/MiraChatitems_1.18.2.jar) |
| **Paper 1.21.11–26.2** | Java 21 baseline; Paper 26.2 may require Java 25 | Not published | [Check releases](https://github.com/FiveSOCE/Mira-Chatitems/releases) |

Install only one versioned JAR. A successful compilation is not a guarantee of in-game feature compatibility.

[Legacy source](https://github.com/FiveSOCE/Mira-Chatitems/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Mira-Chatitems) · [All releases](https://github.com/FiveSOCE/Mira-Chatitems/releases)

## Download

**Latest compatibility release: v0.1.8**

[**Download MiraChatItems-0.1.8.jar**](https://github.com/FiveSOCE/Mira-Chatitems/releases/download/v0.1.8/MiraChatItems-0.1.8.jar)

[View all releases](https://github.com/FiveSOCE/Mira-Chatitems/releases)

Clickable, view-only chat links for player items and storage.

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
