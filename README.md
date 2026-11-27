
## Version-specific source branches

- **Modern Paper 1.21.11 and newer:** [main](https://github.com/FiveSOCE/Mira-Chatitems/tree/main) (existing implementation, retained unchanged).
- **Legacy Paper 1.18.2 / Java 17:** [compat/1.18.2](https://github.com/FiveSOCE/Mira-Chatitems/tree/compat/1.18.2) (migration branch, with an automated compile check).

**Important:** The legacy branch explicitly targets the Paper 1.18.2 API, but runtime support and working release downloads are **not yet verified**. Do not substitute the modern JAR for the legacy version. The build workflow must pass and 1.18.2 server testing must be completed before this can be marked a supported release.

# MiraChatItems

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
