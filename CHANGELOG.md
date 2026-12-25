# Changelog

All notable changes to this unofficial Marrow port of Shulker Box Tooltip are recorded here.

## 2026-12-25 v0.0.2

### Bug fixes

- The config screen no longer draws over, takes keys from, or closes the screen of another mod or a Minecraft screen that replaced it. ([#2](https://github.com/MarrowMC/shulkerboxtooltip/pull/2))

Requires Marrow `v0.3.8+`.

**Full Changelog**: https://github.com/MarrowMC/shulkerboxtooltip/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Preview Any Container in Your Inventory**: Hold `Left Shift` for a compact merged preview (with `1.2k`-style counts) or `Left Shift + Left Alt` for the exact slot-by-slot grid across all 68 explicit containers, including dyed shulker boxes, copper chests, wooden shelves, barrels, hoppers, dispensers, furnaces, chiseled bookshelves, lecterns, and generic `minecraft:container` items like crafters. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- **Lock Tooltips and Inspect Nested Items**: Hold `Left Control` to lock an open preview and move your cursor over any item inside to read its full styled tooltip (custom names, enchantments, potion effects, and attribute modifiers) or inspect nested shulker boxes inside an Ender Chest. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- **Live Ender Chest Sync and Persistent Cache**: Hover an Ender Chest item to inspect your own live-synced contents with full item components and nested containers, backed by a checksummed per-world cache that survives save, quit, and relaunch. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- **Scroll Bundles Past 12 Items**: Switch `Theme (Bundle)` to `Vanilla+` or `ShulkerBoxTooltip` to view every item in a bundle, scroll-select past vanilla's 12-item display cap, and read the centered selected-item name above the tooltip. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- **Native 5-Tab Config Screen**: Run `/shulkerboxtooltip` or `/sbt` to adjust all 22 options and 37 hex color tints live with swatches, per-row Reset and Undo, keybind capture, and persistence to `config/shulkerboxtooltip.bcfg`. ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9))

### Previews & Tooltips

#### Improvements

- Added 68 explicit preview providers (17 shulker boxes, chest, 8 copper chests, trapped chest, barrel, 3 furnaces, dropper, dispenser, hopper, brewing stand, chiseled bookshelf, decorated pot, 12 wooden shelves, lectern, Ender Chest, and 17 bundles), `GenericContainerPreviewProvider`, priority-based `ProviderRegistry`, and 15-field `OverridingPreviewProvider` for `custom_data.shulkerboxtooltip` (JSON and canonical NBT). ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9), [#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- Wired live `HOOK_ITEM_TOOLTIP` and post-GUI `on_hud_2d` rendering for standalone vanilla Minecraft `26.4.1`, including `ModPreviewRenderer` (tinted 9-slice stone bevels, `18x18` slots, dimmed inactive/excessive slots), `VanillaPreviewRenderer` (`24x24` bundle-style grid), two-pass icon/count drawing, and `Inside` / `Outside` / `Outside Top` / `Outside Bottom` placement with automatic side-flip and screen-edge clamping. Requires Marrow `v0.3.7+` (`0bf3194f`+, `SDK_SCHEMA_HASH = 0x0FDF12AB58B9DC26`). ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- Added zero-allocation compact merging (`SEPARATE`, `FIRST_ITEM`, `IGNORE`), ordering (`STACK_SIZE`, `PREVIEW_ORDER`), `alwaysOn`, `swapModes`, and abbreviated item counts (`1.2k`, `10k`, `1.2M`, `1.5G`, or exact). ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9))
- Added `SlotTooltipLock` with `Ui.item_tooltip_lines` rich-text rendering (including `§#RRGGBB` to `§x` hex normalization and italic/color style preservation) and bounded nested container previews (depth `<= 4`). ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- Added `Vanilla` / `Modded` / `None` tooltip modes, `Hide` / `Simple` / `Advanced` loot-table info without unpacking or leaking loot seeds, `hideShulkerBoxLore`, `tooltip_display.hide_tooltip` suppression, and clean suppression on `F1`, `ChatScreen`, `PauseScreen`, and outside container screens. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))
- Added live `HOOK_SCREEN_MOUSE` bundle scroll-wheel selection via `MenuWrite.menu_select_bundle_item` past vanilla's 12-item cap, with a centered selected-item hover-name tooltip anchored above the topmost tooltip or preview box. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))

### Ender Chest Sync & Persistence

#### Improvements

- Added protocol `2.0` handshake and Ender Chest sync (`NONE`, `ACTIVE` with 1000 ms debounce, `PASSIVE` on hover) with fail-closed codecs, owner-only isolation (no player ID in `C2SEnderChestUpdateRequest`), and per-player rate limits. ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9))
- Extended `S2CEnderChestUpdate` (`S2C_EC_FLAG_HAS_MCP1`, max 64 KiB, 32 KiB/slot) and the `xxh64`-checksummed `SBEC` v2 cache (backward-compatible with v1) to transfer and persist loot-seed-stripped `MCP1` item component blobs, plus `EnderChestScreenDetector` fallback capture on screen close. ([#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))

### Config, UI & Localization

#### Improvements

- Added the native 5-tab `ConfigScreen` (`Preview`, `Tooltip`, `Colors`, `Controls`, `Server`) opened via `/shulkerboxtooltip [config]` or `/sbt [config]`, covering 22 options and 37 hex color entries with live swatches, Reset (`R`) and Undo (`U`), keybind capture (`Escape` unbinds), unsaved-changes confirmation, restart-required notice, and HUD exclusion bounds. ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9))
- Included all 17 upstream MIT translation files under `assets/shulkerboxtooltip/lang/` (103 `en_us` keys) with active-locale lookup and built-in `en_us` fallback. ([`412578d`](https://github.com/MarrowMC/shulkerboxtooltip/commit/412578d8ab1ecf9060028575bf3181da3775fbc9), [#1](https://github.com/MarrowMC/shulkerboxtooltip/pull/1))

**Note:** Unofficial Marrow port of [MisterPeModder/ShulkerBoxTooltip](https://github.com/MisterPeModder/ShulkerBoxTooltip) `v5.4.4+26.4` (`MIT`), not made by, endorsed by, or affiliated with the upstream authors. Original mod by Yanis Guaye (MisterPeModder) and upstream contributors (see `THIRD_PARTY_NOTICES.md`).

**Full Changelog**: https://github.com/MarrowMC/shulkerboxtooltip/commits/v0.0.1
