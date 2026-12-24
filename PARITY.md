# Parity Manifest: `shulkerboxtooltip`

- **Upstream:** `https://github.com/MisterPeModder/ShulkerBoxTooltip`
- **Pinned branch / tag / commit:** `26.4.x` / `v5.4.4+26.4` / `93da9fd282ebb1cc269971520cec91a8fb01561c`
- **Upstream license:** MIT (`LICENSE-UPSTREAM`, blob `181b149446097728ab6d73357d08868cbf78d6e1`)
- **Target:** Standalone vanilla Minecraft `26.4.1`, Marrow SDK `0.3.6` (audited at snapshot `f2ab81b0`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Resource namespace:** `shulkerboxtooltip`

## Summary of Core Blockers

| ID | Severity | Missing Marrow Core Primitive |
|---|---|---|
| `GAP-SBT-1` | Critical | Read `ItemStack` `minecraft:container`, `bundle_contents`, `container_loot` (without unpacking), `block_entity_data` (lectern `Book`), `tooltip_display.hide_tooltip`, and `custom_data`; expose `meta_id` on menu slots and child stacks; dedicated-server `MCP1` component export/import |
| `GAP-SBT-2` | Critical | Vanilla `AbstractContainerScreen` hovered/focused `SlotWidget` (`slot_index`, GUI rect, `meta_id`, keyboard focus) and open screen title / translation key (`container.enderchest`) |
| `GAP-SBT-3` | Critical | Vanilla item tooltip hook (`HOOK_ITEM_TOOLTIP`): append styled lines, suppress `ItemContainerContents` / `LORE` / `getTooltipImage`, reserve embedded `ClientTooltipComponent` `(w, h)`, report placed tooltip/image rect, lock slot tooltip (clearing competing `deferredTooltip`), and query `Screen.getTooltipFromItem` / `getStyledHoverName` for `(item_hash, meta_id)` |
| `GAP-SBT-4` | Critical | Server-side `WorldRead.player_ender_chest_revision` and `player_ender_chest_slots` (27 slots, `PlayerEnderChestContainer`) plus authoritative per-player `WorldRead.player_dim` |
| `GAP-SBT-5` | Parity | `MenuWrite.menu_select_bundle_item(container_id, slot, selected_index)` (`BundleItem.toggleSelectedItem` + `ServerboundSelectBundleItemPacket`) bypassing vanilla's 12-item display cap |
| `GAP-SBT-6` | Note | Optional/shared: `TBL_KEYBIND` -> `Options.keyMappings` (upstream SBT intentionally does not register vanilla `KeyMapping`s), mod-drawer config-screen button (ModMenu equivalent; `/shulkerboxtooltip` works now), `Assets.localize` active-locale/vanilla-key fallback |

Note: Rows marked `blocked:GAP-SBT-*` have their Blood-side logic, data tables, and `SimHost` unit tests **complete**; only the live Minecraft `26.4.1` host wiring is blocked.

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
| `shulker_box` + 16 dyed shulker boxes | 17 | 27 | 9 | Yes (`???????` on `HIDE`) | `SHULKER_BOX` + 16 dyed | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `chest` | 1 | 27 | 9 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `copper_chest` (4 weathering + 4 waxed) | 8 | 27 | 9 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `trapped_chest` | 1 | 27 | 9 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `barrel` | 1 | 27 | 9 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `furnace`, `blast_furnace`, `smoker` | 3 | 3 | 3 | No | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `dropper`, `dispenser` | 2 | 9 | 3 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `hopper` | 1 | 5 | 5 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `brewing_stand` | 1 | 5 | 5 | No | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `chiseled_bookshelf` | 1 | 6 | 3 | No | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `decorated_pot` | 1 | 1 | 1 | Yes | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| Wooden shelves (12 wood types incl. `pale_oak`, `bamboo`, `crimson`, `warped`) | 12 | 3 | 3 | No | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `lectern` (`block_entity_data.Book`) | 1 | 1 | 1 | No | `DEFAULT` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `ender_chest` (server sync + client cache) | 1 | 27 | `defaultMaxRowSize` | No | `ENDER_CHEST` (`#0b4b41`) | done | `blocked:GAP-SBT-2,GAP-SBT-3,GAP-SBT-4` |
| `bundle` + 16 dyed bundles | 17 | 64 (active = `size`) | 8 (if default 9) | No | `BUNDLE` (`#844b2b`) + 16 dyed | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `GenericContainerPreviewProvider` (any item with `minecraft:container`, e.g. `crafter`, `campfire`, `soul_campfire`, `jukebox`, modded; priority `0`) | 1 | 27 | 9 | Yes | `GENERIC_CONTAINER` | done | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `OverridingPreviewProvider` (all 15 `custom_data.shulkerboxtooltip` fields) | 1 | override | override | inherits | override (key or RGB int) | done | `blocked:GAP-SBT-1` |
| Priority-based `ProviderRegistry` | 1 | - | - | - | - | done | done |

Note on `crafter`, `campfire`, and `jukebox`: in upstream `ShulkerBoxTooltip.java` (`v5.4.4+26.4`), these are not separately registered; they are handled via `GenericContainerPreviewProvider` whenever they carry `minecraft:container`.

### 7b. Preview Modes, Renderers, and Tooltip Behavior

| Feature | Blood Logic | Live `26.4.1` Status |
|---|---|---|
| Compact mode (`SEPARATE`, `FIRST_ITEM`, `IGNORE`) | done (`merge.blood`) | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| Compact sort (`STACK_SIZE` with `first_slot` tie-break, `PREVIEW_ORDER`) | done (`merge.blood`) | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| Full mode (exact slot-by-slot grid, inactive `0x40` / excessive `0x70` overlays) | done (`renderer.blood`) | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-3` |
| `alwaysOn` and `swapModes` | done (`providers.blood`) | `blocked:GAP-SBT-2,GAP-SBT-3` |
| `shortItemCounts` (`abbreviateInteger`, incl. `i32.MIN -> "-2G"`, `1.2k`, `10k`, `1.2M`, `1.5G`) | done (`lib.blood`) | `blocked:GAP-SBT-1,GAP-SBT-3` |
| `ModPreviewRenderer` (tinted 9-slice stone frame, `18x18` slots, `14 + cols*18` x `14 + rows*18`) | done (`renderer.blood`) | `blocked:GAP-SBT-3` |
| `VanillaPreviewRenderer` (`24x24` bundle-style slots, centered, outside tooltip plate) | done (`renderer.blood`) | `blocked:GAP-SBT-3` |
| `PreviewPosition` (`INSIDE`, `OUTSIDE` auto-flip, `OUTSIDE_TOP`, `OUTSIDE_BOTTOM`, side-flip gap 24, strict X/Y clamping) | done (`layout.blood`) | `blocked:GAP-SBT-3` |
| `SlotTooltipLock` (mouse lock + keyboard-focus rect lock, creative-tab overlap suppression, reset on screen close) | done (`layout.blood`) | `blocked:GAP-SBT-2,GAP-SBT-3` |
| Locked-preview inner-item hover tooltip (`Screen.getTooltipFromItem`, bounded depth `<= 4`) | done (`renderer.blood`) | `blocked:GAP-SBT-1,GAP-SBT-3` |
| Bundle selected-item highlight and centered hover-name tooltip | done (`renderer.blood`) | `blocked:GAP-SBT-1,GAP-SBT-3` |
| Bundle scroll-wheel selection past 12-item cap + compact sorted order | done (`merge.blood`) | `blocked:GAP-SBT-1,GAP-SBT-2,GAP-SBT-5` |
| Tooltip summary lines (`Contains %s stack(s)`, `Empty`, `no_cache`, `???????`, `Has loot table`, `Loot Table: <id>`) | done (`providers.blood`) | `blocked:GAP-SBT-1,GAP-SBT-3` |
| Styled key hints (gold key + white action) | done (`providers.blood`) | `blocked:GAP-SBT-3` |
| Suppress vanilla `ItemContainerContents.addToTooltip` when `tooltip.type != VANILLA` | done (`providers.blood`) | `blocked:GAP-SBT-3` |
| Suppress vanilla `DataComponents.LORE` on shulker boxes when `hideShulkerBoxLore` | done (`providers.blood`) | `blocked:GAP-SBT-3` |
| Honor `DataComponents.TOOLTIP_DISPLAY.hideTooltip()` | done (`providers.blood`) | `blocked:GAP-SBT-1` |
| `EnderChestScreenDetector` (capture cache on closing Ender Chest screen) | done (`net_sync.blood`) | `blocked:GAP-SBT-2` |
| Native 5-tab `ConfigScreen` (tabs, list well, scrollbar, `R`/`U`, swatches, key capture, validation, discard modal, restart modal, two-step `Escape`, HUD exclusion) | done (`config_screen.blood`) | done (via `/shulkerboxtooltip`; `Exit Minecraft` button omitted as unprivileged mods cannot call `Minecraft.stop()`) |
| Overlay suppression on `F1`, `PauseScreen`, and outside container screens | done (`hooks.blood`) | done |

## 8. Keybinds (Upstream: 3 config-managed keys, 0 vanilla `KeyMapping`s)

| Binding | Default | Mode | Rebinding | Status |
|---|---|---|---|---|
| `controls.preview_key` | `key.keyboard.left.shift` (340) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |
| `controls.full_preview_key` | `key.keyboard.left.alt` (342) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |
| `controls.lock_tooltip_key` | `key.keyboard.left.control` (341) | Hold | `ConfigScreen` Controls tab (`Escape` unbinds) | done |

## 9. Commands (Upstream: 0; Marrow port: 1 client command)

| Command | Side | Permission | Purpose | Status |
|---|---|---|---|---|
| `/shulkerboxtooltip [config]`, `/sbt [config]` | Client (`HOOK_CLIENT_COMMAND`) | None (client-only) | Opens native `ConfigScreen` (replaces ModMenu entrypoint; see `GAP-SBT-6`) | done |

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
| `shulkerboxtooltip:ec_update_req` | C2S | 4 B exact | Magic `SBT2`, no player ID field, requires prior handshake, 500 ms rate limit, gated by `ender_chest_sync_type != NONE` | `blocked:GAP-SBT-4` (codec & gate done; server EC read blocked) |
| `shulkerboxtooltip:s2c_handshake` | S2C | 16 B exact | Magic `SBT2`, strict bool/enum/zero-pad, updates `active_cfg.server` without mutating `saved_cfg` | done |
| `shulkerboxtooltip:ec_update` | S2C | 8..764 B | Magic `SBT2`, `0..=27` unique slots, `1..=99` count, valid flags/damage/`meta_id`, updates synced + `SBEC` cache | `blocked:GAP-SBT-4` (and `GAP-SBT-1` for dedicated-server `meta_id`) |

## 12-16. Visuals, Audio, Localization, Interop, Security

| Surface | Upstream Count | Status | Notes |
|---|---|---|---|
| 12. Visuals / GUI sprites | 1 (`shulker_box_tooltip.png`) | done | Replaced with clean-room Marrow `SPR_PANEL_LIGHT` + `SPR_SLOT_LIGHT` 9-slice bevels tinted in RGBA; `icon.png`/`banner.png` excluded |
| 13. Audio | 0 | n/a | No sounds in upstream |
| 14. Localization | 17 `lang/*.json` (103 `en_us` keys) | done | All 17 files included verbatim under MIT; built-in `en_us` fallback in `i18n.blood` |
| 15. Cross-mod interop | `ShulkerBoxTooltipApi`, `ModMenu` | done / `GAP-SBT-6` | `ProviderRegistry` supports priority registration; `ConfigScreen` publishes HUD exclusion rects for `JEI` |
| 16. Security & invariants | - | done | Owner-only EC sync, no player ID in C2S request, `sender_id == 0` rejected, rate limits, 1000 ms debounce, bounded slots (`256`) & depth (`4`), saturating `i64` merge, fail-closed codecs & `SBEC` `xxh64` checksum, loot-table contents never leaked, session-only UI state |