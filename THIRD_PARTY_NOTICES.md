# Third-Party Notices

`shulkerboxtooltip` is an **unofficial Marrow port** of **Shulker Box Tooltip** written in clean-room Blood for standalone Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with MisterPeModder (Yanis Guaye) or Mojang Studios.

## Upstream Project

- **Name:** Shulker Box Tooltip
- **Repository:** https://github.com/MisterPeModder/ShulkerBoxTooltip
- **Branch / Tag:** `26.4.x` / `v5.4.4+26.4`
- **Pinned Commit SHA:** `56763e01f518bb3eb19572aceb39e2a365a20d44`
- **License:** MIT License (`Copyright (c) 2019 Yanis Guaye`), reproduced verbatim in `LICENSE-UPSTREAM`
- **License Blob SHA (git):** `181b149446097728ab6d73357d08868cbf78d6e1`
- **Author:** MisterPeModder (Yanis Guaye)
- **Upstream Contributors (per `fabric.mod.json` and `changelog.txt`):** Samekichi, disguys, Felix14-v2, egeesin, gbl, gyular, notlin4, JustEmo, ReneMuetti, yichifauzi, Alexander317, TheLegendofSaram, yumunet, Texaliuz, pilahito, mpustovoi, camdencove, WyattMarks, lishhhhmm, Fhilips613, Q2297045667, Hexasan, Lucanoria, Mark1ed, Nadios_kox, and Crowdin translators.

## Included Upstream Assets

All 18 localization files under `assets/shulkerboxtooltip/lang/` are copied from `common/src/main/resources/assets/shulkerboxtooltip/lang/` at commit `56763e01f518bb3eb19572aceb39e2a365a20d44` under the upstream MIT License:

`de_de.json`, `en_gb.json`, `en_ud.json`, `en_us.json`, `es_ar.json`, `es_es.json`, `es_mx.json`, `fr_fr.json`, `it_it.json`, `ja_jp.json`, `ko_kr.json`, `pl_pl.json`, `pt_br.json`, `ru_ru.json`, `tr_tr.json`, `uk_ua.json`, `zh_cn.json`, `zh_tw.json`.

No nested non-permissive license files, sounds, or fonts exist in the upstream repository at the pinned commit.

## Excluded Upstream Assets

- `common/src/main/resources/assets/shulkerboxtooltip/textures/gui/sprites/shulker_box_tooltip.png` (and `.mcmeta`): excluded to avoid bundling art derived from vanilla container GUI sheets. Replaced with Marrow's native `kit_vanilla` / `theme` 9-slice pixel-art bevels (`SPR_PANEL_LIGHT` and `SPR_SLOT_LIGHT`) tinted dynamically in Blood.
- `fabric/src/main/resources/assets/shulkerboxtooltip/icon.png`, `neoforge/src/main/resources/icon.png`, and `neoforge/src/main/resources/banner.png`: excluded (contain rendered vanilla shulker box imagery). `assets/shulkerboxtooltip/icon.png` in this repository is original clean-room 64x64 pixel art created for the Marrow port (MIT).
- All upstream Java source, Gradle wrapper/scripts, and Fabric/NeoForge loader glue: excluded; all `.blood` code is written clean-room for standalone Marrow.