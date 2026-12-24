# Shulker Box Tooltip (Unofficial Marrow Port)

An **unofficial Marrow port** of [Shulker Box Tooltip](https://github.com/MisterPeModder/ShulkerBoxTooltip) (`v5.4.4+26.4`, MIT, by MisterPeModder / Yanis Guaye), written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with MisterPeModder or Mojang Studios.

## Status

**Pre-release (blocked on Marrow core SDK primitives).** No `v0.0.1` tag is published yet.

All mod-side logic, data tables, renderers, networking, persistence, translations, and the native 5-tab configuration screen are implemented and unit-tested against Marrow `0.3.6` (`f2ab81b0`). Live in-game container tooltip previews and server Ender Chest reads are waiting on 5 general Marrow core primitives (`GAP-SBT-1` through `GAP-SBT-5`), tracked in [`PARITY.md`](PARITY.md).

## Features Implemented

- **68 explicit preview providers + generic fallback:** All 17 shulker boxes, chest, all 8 copper chests (weathering + waxed), trapped chest, barrel, furnace, blast furnace, smoker, dropper, dispenser, hopper, brewing stand, chiseled bookshelf, decorated pot, all 12 wooden shelves, lectern, Ender Chest, and all 17 bundles, plus `GenericContainerPreviewProvider` (any item with `minecraft:container`, covering crafters, campfires, jukeboxes, and modded containers) and `OverridingPreviewProvider` (all 15 data-driven `custom_data.shulkerboxtooltip` fields).
- **Compact and full preview modes:** Zero-allocation stack merging (`SEPARATE`, `FIRST_ITEM`, `IGNORE`), ordering (`STACK_SIZE`, `PREVIEW_ORDER`), `alwaysOn`, `swapModes`, abbreviated counts (`1.2k`, `10k`, `1.2M`, `1.5G`, or exact), and bundle scroll-selection mapping across all slots.
- **Themes, colors, and placement:** `ShulkerBoxTooltip` (tinted 9-slice stone frame with `18x18` recessed slots, inactive/excessive slot dimming) and `Vanilla` (`24x24` bundle-style grid), `BundleTheme` (`VANILLA`, `VANILLA_PLUS`, `SHULKERBOXTOOLTIP`), all 37 customizable `ColorKey` entries matching Minecraft `26.4.1` dye tints, `INSIDE` / `OUTSIDE` / `OUTSIDE_TOP` / `OUTSIDE_BOTTOM` placement with side-flip and strict screen-edge clamping, and `SlotTooltipLock` state machine.
- **Tooltip text and loot-table safety:** `VANILLA` / `MOD` / `NONE` tooltip modes, `HIDE` / `SIMPLE` / `ADVANCED` loot-table info (never revealing ungenerated loot), `hideShulkerBoxLore`, `tooltip_display.hide_tooltip` handling, and styled key hints.
- **Ender Chest sync and fallback cache:** Protocol `2.0` handshake and Ender Chest sync (`NONE`, `ACTIVE` with 1000 ms debounce, `PASSIVE` on hover), strict exact-length fail-closed packet codecs, per-player rate limiting, owner-only isolation (no player ID in `C2SEnderChestUpdateRequest`), and checksummed (`SBEC` v1 + `xxh64`) per-world / per-server client cache via `marrow.Save`.
- **Native 5-tab configuration screen:** Open in-game with `/shulkerboxtooltip` (or `/shulkerboxtooltip config`, `/sbt`). Covers all 22 options and 37 hex color entries with live swatches, per-entry Reset (`R`) and Undo (`U`), keybind capture (`Escape` unbinds), validation, unsaved-changes confirmation, restart-required notice, and two-step `Escape`. Persisted to `config/shulkerboxtooltip.bcfg`.
- **Localization:** All 17 upstream MIT translation files under `assets/shulkerboxtooltip/lang/` plus built-in `en_us` fallback.

## Minimal Capabilities

`marrow.blood` requests only `[.WorldRead, .Input, .Hud, .Assets, .Net, .Save]` (no `.WorldWrite`, no `.Render`, no host capabilities, and `caps: []` with zero FFI in `package.blood`).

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
```

## License and Attribution

- Port code: MIT License ([`LICENSE`](LICENSE)).
- Upstream Shulker Box Tooltip (`93da9fd282ebb1cc269971520cec91a8fb01561c`): MIT License, Copyright (c) 2019 Yanis Guaye ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance, contributor credits, and asset exclusions: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).