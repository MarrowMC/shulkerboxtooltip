# Parity Manifest: `shulkerboxtooltip`

- **Upstream:** `https://github.com/MisterPeModder/ShulkerBoxTooltip`
- **Pinned branch / tag / commit:** `26.4.x` / `v5.4.4+26.4`+4 / `56763e01f518bb3eb19572aceb39e2a365a20d44`
- **Upstream license:** MIT (`LICENSE-UPSTREAM`, blob `181b149446097728ab6d73357d08868cbf78d6e1`)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow SDK `^0.3.10` (earlier live E2E verified on Marrow `v0.3.9` / snapshot `40b25370`; `shulkerboxtooltip.api.v1` uses `Core.service_*` added in `v0.3.10`, checked/tested/fused/packed on `v0.3.22`)
- **Resource namespace:** `shulkerboxtooltip`
- **Parity summary:** **71/71 applicable rows `done`** (7 `n/a` zero-count surfaces, `0` remaining, `0` blocked).

All five earlier Marrow core gaps (`GAP-SBT-1` through `GAP-SBT-5`) are resolved in Marrow `0bf3194f` (`HOOK_ITEM_TOOLTIP` bit 50, `HOOK_SCREEN_MOUSE`, component/container/loot/lectern/custom-data reads, `MCP1` export and client interning, server Ender Chest reads, and `MenuWrite.menu_select_bundle_item`).

## 1-6. Content Surfaces (Upstream Count: 0)

| Surface | Upstream Count | Status | Notes |
|---|---|---|---|
| 1. Blocks | 0 | n/a | Utility tooltip mod; registers no blocks |
| 2. Items | 0 | n/a | Registers no items |
| 3. Creative tabs | 0 | n/a | Registers no creative tabs |
| 4. Recipes | 0 | n/a | Registers no recipes |
| 5. Data and worldgen | 0 | n/a | No `data/` folder in upstream |
| 6. Entities, effects, fluids, particles | 0 | n/a | None in upstream |

## 7. Preview Providers, GUIs, HUDs, and Tooltips

### 7a. Preview Providers (Upstream: 68 explicit + 1 generic + 1 override wrapper)

| Provider / Item Group | Count | Slots | Row Size | Loot Table | Color Key | Blood Logic | Live `26.4.1` Status |
|---|---|---|---|---|---|---|---|
| `shulker_box` + 16 dyed shulker boxes | 17 | 27 | 9 | Yes (`???????` on `HIDE`) | `SHULKER_BOX` + 16 dyed | done | done |
| `chest` | 1 | 27 | 9 | Yes | `DEFAULT` | done | done |
| `copper_chest` (4 weathering + 4 waxed) | 8 | 27 | 9 | Yes | `DEFAULT` | done | done |
| `trapped_chest` | 1 | 27 | 9 | Yes | `DEFAULT` | done | done |
| `barrel` | 1 | 27 | 9 | Yes | `DEFAULT` | done | done |
| `furnace`, `blast_furnace`, `smoker` | 3 | 3 | 3 | No | `DEFAULT` | done | done |
| `dropper`, `dispenser` | 2 | 9 | 3 | Yes | `DEFAULT` | done | done |
| `hopper` | 1 | 5 | 5 | Yes | `DEFAULT` | done | done |
| `brewing_stand` | 1 | 5 | 5 | No | `DEFAULT` | done | done |
| `chiseled_bookshelf` | 1 | 6 | 3 | No | `DEFAULT` | done | done |
| `decorated_pot` | 1 | 1 | 1 | Yes | `DEFAULT` | done | done |
| Wooden shelves (12 wood types incl. `pale_oak`, `bamboo`, `crimson`, `warped`) | 12 | 3 | 3 | No | `DEFAULT` | done | done |
| `lectern` (`block_entity_data.Book`) | 1 | 1 | 1 | No | `DEFAULT` | done | done |
| `ender_chest` (server sync + client cache) | 1 | 27 | `defaultMaxRowSize` | No | `ENDER_CHEST` (`#0b4b41`) | done | done |
| `bundle` + 16 dyed bundles | 17 | 64 (active = `size`) | 8 (if default 9) | No | `BUNDLE` (`#844b2b`) + 16 dyed | done | done |
| `GenericContainerPreviewProvider` (any item with `minecraft:container`, e.g. `crafter`, `campfire`, `soul_campfire`, `jukebox`, modded; priority `0`) | 1 | 27 | 9 | Yes | `GENERIC_CONTAINER` | done | done |
| `OverridingPreviewProvider` (all 15 `custom_data.shulkerboxtooltip` fields, JSON + canonical NBT) | 1 | override | override | inherits | override (key or RGB int) | done | done |
| Priority-based `ProviderRegistry` | 1 | - | - | - | - | done | done |

Note on `crafter`, `campfire`, and `jukebox`: in upstream `ShulkerBoxTooltip.java` (`v5.4.4+26.4`), these are not separately registered; they are handled via `GenericContainerPreviewProvider` whenever they carry `minecraft:container`.

### 7b. Preview Modes, Renderers, and Tooltip Behavior

| Feature | Blood Logic | Live `26.4.1` Status |
|---|---|---|
| Compact mode (`SEPARATE`, `FIRST_ITEM`, `IGNORE`) | done (`merge.blood`) | done |
| Compact sort (`STACK_SIZE` with `first_slot` tie-break, `PREVIEW_ORDER`) | done (`merge.blood`) | done |
| Full mode (exact slot-by-slot grid, inactive `0x40` / excessive `0x70` overlays) | done (`renderer.blood`) | done |
| `alwaysOn` and `swapModes` | done (`providers.blood`) | done |
| `shortItemCounts` (`abbreviateInteger`, incl. `i32.MIN -> "-2G"`, `1.2k`, `10k`, `1.2M`, `1.5G`) | done (`lib.blood`) | done |
| `ModPreviewRenderer` (tinted 9-slice stone frame, `18x18` slots, `14 + cols*18` x `14 + rows*18`) | done (`renderer.blood`) | done |
| `VanillaPreviewRenderer` (`24x24` bundle-style slots, centered, outside tooltip plate) | done (`renderer.blood`) | done |
| `PreviewPosition` (`INSIDE`, `OUTSIDE` auto-flip, `OUTSIDE_TOP`, `OUTSIDE_BOTTOM`, side-flip gap 24, strict X/Y clamping) | done (`layout.blood`) | done |
| `SlotTooltipLock` (mouse lock + sticky keyboard-focus rect lock per upstream `56763e0`, creative-tab overlap suppression, reset on screen close) | done (`layout.blood`, `hooks.blood`) | done (56763e0 verified on `SimHost`) |
| Locked-preview inner-item hover tooltip (rich styled lines + nested container preview, bounded depth `<= 4`) | done (`renderer.blood`, `hooks.blood`) | done |
| Bundle selected-item highlight and centered hover-name tooltip | done (`renderer.blood`, `hooks.blood`) | done |
| Bundle scroll-wheel selection past 12-item cap + compact sorted order | done (`merge.blood`, `hooks.blood`) | done |
| Tooltip summary lines (`Contains %s stack(s)`, `Empty`, `no_cache`, `???????`, `Has loot table`, `Loot Table:` + `<id>`) | done (`providers.blood`) | done |
| Styled key hints (gold key + white action) | done (`providers.blood`) | done |
| Suppress vanilla `ItemContainerContents.addToTooltip` when `tooltip.type != VANILLA` | done (`providers.blood`, `hooks.blood`) | done |
| Suppress vanilla `DataComponents.LORE` on shulker boxes when `hideShulkerBoxLore` | done (`providers.blood`, `hooks.blood`) | done |
| Honor `DataComponents.TOOLTIP_DISPLAY.hideTooltip()` | done (`providers.blood`, `hooks.blood`) | done |
| `EnderChestScreenDetector` (capture cache on closing Ender Chest screen) | done (`net_sync.blood`, `hooks.blood`) | done |
| Native 5-tab `ConfigScreen` (tabs, list well, scrollbar, `R`/`U`, swatches, key capture, validation, discard modal, restart modal, two-step `Escape`, HUD exclusion) | done (`config_screen.blood`) | done |
| Overlay suppression on `F1`, `PauseScreen`, `ChatScreen`, and outside container screens | done (`hooks.blood`) | done |

## 8. Keybinds (Upstream: 3 config-managed keys, 0 vanilla `KeyMapping`s)

| Binding | Default | Mode | Rebinding | Status |
|---|---|---|---|---|
| `controls.preview_key` | `key.keyboard.left.shift` (340) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |
| `controls.full_preview_key` | `key.keyboard.left.alt` (342) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |
| `controls.lock_tooltip_key` | `key.keyboard.left.control` (341) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |

## 9. Commands (Upstream: 0; Marrow port: 1 client command)

| Command | Side | Permission | Purpose | Status |
|---|---|---|---|---|
| `/shulkerboxtooltip [config]`, `/sbt [config]` | Client (`HOOK_CLIENT_COMMAND`) | None (client-only) | Opens native `ConfigScreen` (deferred until `ChatScreen` closes) | done |

## 10. Config (Upstream: 22 options + 37 color keys = 59 settings)

| Category | Option | Type | Default | Side / Flags | Status |
|---|---|---|---|---|---|
| `preview` | `enable` | bool | `true` | Client | done |
| `preview` | `swap_modes` | bool | `false` | Client | done |
| `preview` | `always_on` | bool | `false` | Client | done |
| `preview` | `compact_preview_nbt_behavior` | enum | `SEPARATE` | Client | done |
| `preview` | `compact_preview_order` | enum | `STACK_SIZE` | Client | done |
| `preview` | `default_max_row_size` | int (`1..=64`) | `9` | Client, `> 0` | done |
| `preview` | `server_integration` | bool | `true` | Client, restart | done |
| `preview` | `theme` | enum | `SHULKERBOXTOOLTIP` | Client | done |
| `preview` | `theme_bundle` | enum | `VANILLA` | Client | done |
| `preview` | `position` | enum | `INSIDE` | Client | done |
| `preview` | `short_item_counts` | bool | `true` | Client | done |
| `preview` | `generic_container_preview` | bool | `true` | Client | done |
| `tooltip` | `show_key_hints` | bool | `true` | Client | done |
| `tooltip` | `type` | enum | `MOD` | Client | done |
| `tooltip` | `loot_table_info_type` | enum | `HIDE` | Client | done |
| `tooltip` | `hide_shulker_box_lore` | bool | `false` | Client | done |
| `colors` | `colored_preview` | bool | `true` | Client | done |
| `colors` | `default.*` (3), `shulker_boxes.*` (17), `bundles.*` (17) | hex RGB | exact `26.4.1` tints | Client | done |
| `controls` | `preview_key`, `full_preview_key`, `lock_tooltip_key` | key | `LSHIFT`, `LALT`, `LCTRL` | Client | done |
| `server` | `client_integration` | bool | `true` | Server, synced, restart | done |
| `server` | `ender_chest_sync_type` | enum | `ACTIVE` | Server, synced, restart | done |

## 11. Networking (Upstream: 2 C2S + 2 S2C, `ProtocolVersion(2, 0)`)

| Channel | Dir | Size | Validation / Trigger | Status |
|---|---|---|---|---|
| `shulkerboxtooltip:c2s_handshake` | C2S | 12 B exact | Magic `SBT2`, major==2, `sender_id != 0`, 1000 ms rate limit, sent on join | done |
| `shulkerboxtooltip:ec_update_req` | C2S | 4 B exact | Magic `SBT2`, no player ID field, requires prior handshake, 500 ms rate limit, gated by `ender_chest_sync_type != NONE` | done |
| `shulkerboxtooltip:s2c_handshake` | S2C | 16 B exact | Magic `SBT2`, strict bool/enum/zero-pad, updates `active_cfg.server` without mutating `saved_cfg` | done |
| `shulkerboxtooltip:ec_update` | S2C | 8 B..64 KiB | Magic `SBT2`, `0..=27` unique slots, `1..=99` count, optional `S2C_EC_FLAG_HAS_MCP1` loot-seed-stripped `MCP1` blobs (max 32 KiB/slot), updates synced + `SBEC` v2 cache | done |

## 12-16. Visuals, Audio, Localization, Interop, Security

| Surface | Upstream Count | Status | Notes |
|---|---|---|---|
| 12. Visuals / GUI sprites | 1 (`shulker_box_tooltip.png`) | done | Replaced with clean-room Marrow `SPR_PANEL_LIGHT` + `SPR_SLOT_LIGHT` 9-slice bevels tinted in RGBA; `icon.png`/`banner.png` excluded |
| 13. Audio | 0 | n/a | No sounds in upstream |
| 14. Localization | 18 `lang/*.json` (103 `en_us` keys) | done | All 18 files (including `pl_pl.json` from upstream `dcdc9c9`) included verbatim under MIT; active-locale lookup with built-in `en_us` fallback in `i18n.blood` |
| 15. Cross-mod interop | `ShulkerBoxTooltipApi`, `ModMenu` | done | `shulkerboxtooltip.api.v1` exposed over `Core.service_*` (`has_services: true`, `api.blood`) with bounded, owner-isolated runtime provider and color-key registration, static `minecraft:container` providers, and dynamic callbacks (`Core.service_call` or `shulkerboxtooltip.preview.v1` topic); `MCAT` metadata + `has_config_screen: true` + `SCREEN_EVENT_OPEN_CONFIG` wired for Mod Menu; `ConfigScreen` publishes HUD exclusion rects for `JEI` |
| 16. Security & invariants | - | done | Owner-only EC sync, no player ID in C2S request, `sender_id == 0` rejected, rate limits, 1000 ms debounce, bounded slots (`256`) & depth (`4`), saturating `i64` merge, fail-closed codecs & `SBEC` v1/v2 `xxh64` checksum, loot-table seeds and contents never leaked, session-only UI state |

## Platform Notes and Verification

- **Marrow SDK gap (`Exit Minecraft` button):** The `Exit Minecraft` button in the restart-required modal is omitted because the Marrow SDK exposes no client-process stop/exit API (`Minecraft.stop()`).
- **Keyboard-lock input source note:** Upstream `56763e0` checks `Minecraft.getLastInputType().isKeyboard()`. Marrow exposes `TOOLTIP_FLAG_KEYBOARD_FOCUS` on `TooltipContext` (no standalone `last_input_type` query), so `on_item_tooltip` latches `is_keyboard_lock` whenever `TOOLTIP_FLAG_KEYBOARD_FOCUS` is observed on a locked slot and keeps pinning to `keyboard_rect` until unlocked.
- **Upstream `ec2c3f1` follow-up:** Between `93da9fd` and `56763e0`, upstream also landed `ec2c3f1` (cancel mouse clicks inside a locked preview window, upstream `#267`). That change is outside `#6` and remains a follow-up for `on_screen_mouse` (`SCREEN_MOUSE_PRESS_PRE`).
- **Mod Menu integration:** `v0.0.2` wires `MCAT` metadata, a clean-room 64x64 pixel-art icon (`assets/shulkerboxtooltip/icon.png`), `has_config_screen: true`, and `SCREEN_EVENT_OPEN_CONFIG` (`SCREEN_FLAG_ALLOW_OVER_MENU`) so clicking Configure in Mod Menu opens `ConfigScreen` from both the Title Screen and the Pause Menu and returns cleanly on close.
- **Verification (`0bf3194f`, Minecraft `26.4.1`):**
  - `marrow check . --strict-wiring`: 1 package, 6 edges, 0 cycles, 0 violations.
  - `marrow test .`: `20/20` passed (including `@budget(max_heap_allocs: 0)` hot-path checks and codec/NBT/layout/merge edge cases).
  - `tests/e2e/01_config_screen_smoke.json` (`1280x720`, `guiScale: 2`): `42/42` passed, exit `0`.
  - `tests/e2e/02_gameplay_previews.json` (`1280x720`, `guiScale: 2`, with save/quit/relaunch): `309/309` passed, exit `0`, `0` traps, `0` quarantined.
  - `tests/e2e/03_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`): `95/95` passed, exit `0`, `0` traps, `0` quarantined.
