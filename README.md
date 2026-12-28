# Shulker Box Tooltip (Unofficial Marrow Port)

![Shulker Box Tooltip preview on Minecraft 26.4.1](docs/cover.webp)

An **unofficial Marrow port** of [Shulker Box Tooltip](https://github.com/MisterPeModder/ShulkerBoxTooltip) (`v5.4.4+26.4`, MIT, by MisterPeModder / Yanis Guaye), written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with MisterPeModder or Mojang Studios.

## Status

**`v0.0.3` pre-release (100% functional parity, `71/71` rows done in [`PARITY.md`](PARITY.md)).**

Requires Marrow `v0.3.10+` (with `HOOK_ITEM_TOOLTIP`, `HOOK_SCREEN_MOUSE`, `HOOK_SCREEN_LIFECYCLE`, and `Core.service_*`) on standalone vanilla Minecraft `26.4.1`.

## Features

- **68 explicit preview providers + generic fallback:** All 17 shulker boxes, chest, all 8 copper chests (weathering + waxed), trapped chest, barrel, furnace, blast furnace, smoker, dropper, dispenser, hopper, brewing stand, chiseled bookshelf, decorated pot, all 12 wooden shelves, lectern (`block_entity_data.Book`), Ender Chest, and all 17 bundles, plus `GenericContainerPreviewProvider` (any item with `minecraft:container`, covering crafters, campfires, jukeboxes, and modded containers) and `OverridingPreviewProvider` (all 15 data-driven `custom_data.shulkerboxtooltip` fields in both JSON and canonical NBT).
- **Compact, full, and locked previews:** Hold `Left Shift` for compact merged previews (`SEPARATE`, `FIRST_ITEM`, `IGNORE`; `STACK_SIZE` or `PREVIEW_ORDER`), `Left Shift + Left Alt` for the exact slot-by-slot grid (with dimmed inactive/excessive slots), and `Left Control` to lock the tooltip and hover inner items for full styled tooltips (enchantments, custom names, potion effects, durability, and nested container previews such as a shulker box inside an Ender Chest, bounded to depth `4`). Supports `alwaysOn`, `swapModes`, and abbreviated counts (`1.2k`, `10k`, `1.2M`, `1.5G`, or exact).
- **Bundles past 12 items:** Choose `Vanilla`, `Vanilla+`, or `ShulkerBoxTooltip` bundle themes. In `Vanilla+` and `ShulkerBoxTooltip`, scroll-wheel selection reaches every item past vanilla's 12-item display cap, updates the open bundle icon and server selection, and shows a centered hover-name tooltip above the topmost box.
- **Themes, colors, and placement:** `ShulkerBoxTooltip` (tinted 9-slice stone frame with `18x18` recessed slots) and `Vanilla` (`24x24` bundle-style grid), all 37 customizable `ColorKey` entries matching Minecraft `26.4.1` dye tints, and `Inside` / `Outside` / `Outside Top` / `Outside Bottom` placement with automatic side-flip and strict screen-edge clamping.
- **Tooltip text and loot-table safety:** `Vanilla` / `Modded` / `None` tooltip modes, `Hide` / `Simple` / `Advanced` loot-table info (never unpacking or leaking loot seeds), `Hide Shulker Box Lore`, `tooltip_display.hide_tooltip` handling, and gold/white styled key hints.
- **Live Ender Chest sync and persistent cache:** Protocol `2.0` handshake and Ender Chest sync (`None`, `Active` with 1000 ms debounce, `Passive` on hover), loot-seed-stripped `MCP1` component blobs for named/enchanted/nested items, strict fail-closed packet codecs, per-player rate limiting, owner-only isolation (no player ID in `C2SEnderChestUpdateRequest`), screen-close fallback capture, and checksummed (`SBEC` v1/v2 + `xxh64`) per-world client cache via `marrow.Save`.
- **Native 5-tab configuration screen:** Open from Mod Menu's Configure button (Title Screen or Pause Menu) or in-game with `/shulkerboxtooltip` (or `/shulkerboxtooltip config`, `/sbt`). Covers all 22 options and 37 hex color entries with live swatches, per-entry Reset (`R`) and Undo (`U`), keybind capture (`Escape` unbinds), validation, unsaved-changes confirmation, restart-required notice, and two-step `Escape`. Persisted to `config/shulkerboxtooltip.bcfg`.
- **Cross-mod runtime API (`shulkerboxtooltip.api.v1`):** Exposes bounded, owner-isolated preview-provider and color-key registration over Marrow's `Core.service_*` bus, supporting static `minecraft:container` providers and dynamic callbacks via `Core.service_call` or the `shulkerboxtooltip.preview.v1` topic.
- **Localization:** All 18 upstream MIT translation files under `assets/shulkerboxtooltip/lang/` (103 `en_us` keys, including `pl_pl.json`) with active-locale lookup and built-in `en_us` fallback.

## Minimal Capabilities

`marrow.blood` requests only `[.WorldRead, .Input, .Hud, .Assets, .Net, .Save, .MenuWrite]` (no `.WorldWrite`, no `.Render`, no host capabilities, and `caps: []` with zero FFI in `package.blood`). `.MenuWrite` is used solely to send bundle selected-item updates when scrolling past vanilla's 12-item cap.

## Default Controls

| Action | Default Key | Config Key |
|---|---|---|
| Open Stack Preview | Left Shift | `controls.preview_key` |
| Open Stack Full Preview | Left Alt | `controls.full_preview_key` |
| Lock Tooltip | Left Control | `controls.lock_tooltip_key` |

## Testing

```sh
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db-dir>
marrow fuse --compile . -o <out-dir>/shulkerboxtooltip.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-db-dir> --release
```

Live headless Minecraft `26.4.1` E2E scenarios and golden snapshots live under [`tests/e2e/`](tests/e2e/):
- `01_config_screen_smoke.json` (`1280x720`, `guiScale: 2`, 42 checks)
- `02_gameplay_previews.json` (`1280x720`, `guiScale: 2`, 309 checks including save/quit/relaunch persistence)
- `03_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`, 95 checks)

## License and Attribution

- Port code: MIT License ([`LICENSE`](LICENSE)).
- Upstream Shulker Box Tooltip (`56763e01f518bb3eb19572aceb39e2a365a20d44`): MIT License, Copyright (c) 2019 Yanis Guaye ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance, contributor credits, and asset exclusions: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
