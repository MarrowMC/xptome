# XP Tome Parity Manifest (`PARITY.md`)

- **Marrow mod ID / repo / package:** `xptome` (`https://github.com/MarrowMC/xptome`)
- **Minecraft resource namespace:** `xpbook` (exact upstream namespace; `ns != mod.id`)
- **Upstream:** `https://github.com/bl4ckscor3/XP-Tome` (branch `26.4`, version `2.5.2`, commit `8d40bd47469501112bf83ef80b6b5e6f35114265`, MIT)
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Audited Marrow snapshot:** `snap-83aa8ee9` (`marrow 0.3.6`, `SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` tag and registry submission held pending `GAP-XPT-01`..`GAP-XPT-07`)

## Summary Counts

| Surface | Upstream count | Done | Blocked | Notes |
| --- | ---: | ---: | ---: | --- |
| Blocks | 0 | 0 | 0 | None upstream |
| Items | 2 | 2 (core) | partial | `xpbook:xp_tome`, deprecated `xpbook:xp_book` |
| Data components | 6 | 6 (via `custom_data`) | 1 (`GAP-XPT-02`) | Lossless JVM `MCP1` sibling read & optional native `DataComponentType` |
| Creative tabs | 2 (vanilla) | 1 | 1 (`GAP-XPT-06`) | `functional_blocks` done; `ingredients` + `insertAfter` blocked |
| Recipes | 1 | 1 | 0 | `xpbook:xp_tome` shaped with `#c:ender_pearls` |
| Tags & advancements | 2 | 2 | 0 | `minecraft:bookshelf_books`, `xpbook:recipes/misc/xp_tome` |
| Entities / effects / fluids / particles | 0 | 0 | 0 | Spawns vanilla `ExperienceOrb` when `retrieve_xp_orbs=true` (`GAP-XPT-04`) |
| Tooltips | 2 | 0 (live) | 2 (`GAP-XPT-01`) | Pure-Blood builders done & tested; awaits `HOOK_ITEM_TOOLTIP` |
| Item fill bar & glint | 2 | 1 (glint on write) | 1 (`GAP-XPT-03`) | `isBarVisible`/`getBarWidth`/`getBarColor` + `/give` `isFoil` blocked |
| Keybinds | 0 | 0 | 0 | None upstream |
| Commands | 0 (+1 port) | 1 | 0 | `/xptome` status/get/set/reset/reload/config/help |
| Config options | 5 | 5 | 0 | `config/xptome.bcfg` + native `kit_vanilla` config screen |
| Networking | 0 (+1 port) | 1 | 0 | `xptome:config_sync` S2C (20 B, validated) |
| Visuals / textures / models | 6 | 6 | 0 | Clean-room MIT `xp_book.png` & `icon.png` (see `THIRD_PARTY_NOTICES.md`) |
| Audio | 3 (vanilla events) | 3 | 0 | Verified via silent OpenAL Soft WAV (`max_volume: -10.2 dB`) |
| Localization | 16 locales | 16 | 0 | Plus `xpbook.tooltip.3` alias & config labels in `en_us.json` |

## 1. Blocks

None in upstream (`0`).

## 2. Items & Data Components

| # | Feature | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 2.1 | `xpbook:xp_tome` registration | `stacksTo(1)`, non-damageable, `Rarity.COMMON`, non-enchantable | `done` | `defs.blood`; verified live on `26.4.1`. |
| 2.2 | `xpbook:xp_book` (deprecated legacy) | `stacksTo(1)`, hidden from creative tabs, `MAX_STORAGE = 1395`, `use()` converts to `xpbook:xp_tome` with `1395 - damage` XP | `done` | `CREATIVE_TAB_HIDDEN`; verified in `SimHost` (`damage=500 -> 895`) and live (`CHECK_LEGACY_CONVERT_OK`). |
| 2.3 | `XPTomeItem.use` store (sneak + RMB) | Stores all player XP (or 1 level / remainder when `store_until_previous_level`), passes if `count > 1`, `stored >= max_xp`, or `xpToStore == 0` | `done` | Live-verified (`CHECK_STORE_1395_OK`, `CHECK_TWO_TOMES_PARTIAL_OK`, `CHECK_STORE_PREV_OK`, `CHECK_OFFHAND_OK`). |
| 2.4 | `XPTomeItem.use` direct retrieve (RMB) | Retrieves all (`ceil(stored * pct)`) or until next level (`floor(want / pct)`), passes if `count > 1` or `stored == 0` | `blocked:GAP-XPT-05` | Planner & live lvl 30 (`1395`), `0.75` tax, and `retrieve_until_next_level` pass; `CMD_PLAYER_XP` delegates to `Player.giveExperiencePoints`, causing `f32` drift on 45/101 levels (live `550` XP -> lvl 19, `PROBE_LVL20_DRIFT_LANDED_19`) and `+13..+305` XP dupes above `2^24`. |
| 2.5 | `XPTomeItem.use` orb retrieve (`retrieve_xp_orbs`) | Spawns `ExperienceOrb` at player position with `amount`, skips `PLAYER_LEVELUP` sound | `blocked:GAP-XPT-04` | Planner emits `TomeAction.RetrieveOrbs`; `hooks.blood` fails closed keeping XP in the tome (`CHECK_ORBS_FAIL_CLOSED_OK`) pending `WorldWrite.spawn_xp_orb`. |
| 2.6 | `xpbook:*` per-stack components (6) | `stored_xp` (`>=0`), `max_xp` (`>=1`), `retrieval_percentage` (`0..=1`), `retrieve_xp_orbs` (unit), `retrieve_until_next_level` (unit), `store_until_previous_level` (unit) | `blocked:GAP-XPT-02` | Stored in canonical sorted `minecraft:custom_data` NBT (`tome_data.blood`), readable via Blood `meta_id` and `ITEM_TEXT_CUSTOM_DATA`. Lossless JVM-originated `MCP1` sibling preservation and optional native `Registries.DATA_COMPONENT_TYPE` registration await `GAP-XPT-02`. |
| 2.7 | Legacy `xp` NBT migration | `ItemStackComponentizationFixMixin` moves `tag.xp` -> `xpbook:stored_xp` | `done` | `decode_tome_from_nbt_doc` reads legacy `xp` when `xpbook:stored_xp` is absent and removes `xp` on write. |
| 2.8 | `use` vs `useOn` & hand priority | Overrides `use` only (not `useOn`); main-hand and offhand supported | `done` | `on_item_action` ignores `ev.face <= 5` and `EV_FLAG_ENTITY_INTERACT`; calls `Core.cancel_event()` when handled (suppresses offhand). |
| 2.9 | Anvil blocking | Fabric `AnvilMenuMixin` cancels `AnvilMenu.createResult` if left or right is `xp_tome` or `xp_book`; NeoForge sets `isCombineRepairable() -> false` | `blocked:GAP-XPT-07` | Vanilla already blocks combining/repairing non-damageable `xp_tome` in Survival, but allows renaming and Creative enchanted-book application; no `AnvilMenu.createResult` veto in `mc264`. |

## 3. Creative Tabs

| # | Tab | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 3.1 | `minecraft:functional_blocks` | `xpbook:xp_tome` after `minecraft:enchanting_table` (`PARENT_AND_SEARCH_TABS`) | `done` | Appended via `#435` (end of tab; exact `insertAfter` tracked in `GAP-XPT-06`). Verified in `01_creative_search_720p.png` with zero stray fallback tab. |
| 3.2 | `minecraft:ingredients` | `xpbook:xp_tome` after `minecraft:book` (`PARENT_AND_SEARCH_TABS`) | `blocked:GAP-XPT-06` | `ItemDef` (`STRIDE_ITEM = 88`) holds only a single `tab_id`. |

## 4. Recipes

| # | Recipe | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 4.1 | `xpbook:xp_tome` | Shaped `[" E ", "EBE", " E "]`, `B = minecraft:book`, `E = #c:ender_pearls` | `done` | `marrow fuse` auto-includes `c:ender_pearls` (314 `c:*` tags); live-verified with vanilla `crafter` (`CHECK_RECIPE_CRAFT_OK`). |

## 5. Data, Tags, and Worldgen

| # | Entry | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 5.1 | `data/minecraft/tags/item/bookshelf_books.json` | Adds `xpbook:xp_tome` | `done` | `replace: false`; live-verified insert/extract on `minecraft:chiseled_bookshelf` (`CHECK_BOOKSHELF_INSERT_OK`, `CHECK_BOOKSHELF_EXTRACT_OK`). |
| 5.2 | `data/xpbook/advancement/recipes/misc/xp_tome.json` | Unlocked by `#c:ender_pearls` or `xpbook:xp_tome` recipe | `done` | Live-verified (`CHECK_ADVANCEMENT_OK` + recipe-unlocked toast). |

## 6. Entities, Effects, Fluids, and Particles

None registered upstream (`0`). Vanilla `ExperienceOrb` spawning is tracked under row `2.5` (`GAP-XPT-04`).

## 7. GUIs, HUDs, and Tooltips

| # | Feature | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 7.1 | `xpbook:xp_tome` hover tooltip | Store hint (gray), retrieve hint (gray), optional `Creates XP orbs` (aqua), `stored/max XP stored` (green `<90%`, yellow `>=90%`, red `>=100%`), honoring `TooltipDisplay` | `blocked:GAP-XPT-01` | `build_tome_tooltip_lines` in `tooltip.blood` implemented and unit-tested; no static `minecraft:lore` baked. Awaits `HOOK_ITEM_TOOLTIP` (Pillar B). |
| 7.2 | `xpbook:xp_book` hover tooltip | `stored/1395 XP stored` (gray) | `blocked:GAP-XPT-01` | `build_old_book_tooltip_lines` implemented and tested (uses `xpbook.tooltip.stored_xp` + aliases `xpbook.tooltip.3` in `en_us.json` to avoid upstream's missing key). |
| 7.3 | Custom XP fill bar | `isBarVisible() = true` (always), `getBarWidth() = floor(13 * stored / max)` (clamped `0..13`), `getBarColor() = hsvToRgb(f / 3, 1, 1)` | `blocked:GAP-XPT-03` | `bar_visible`, `bar_width`, `bar_color_rgb` implemented and tested; `MarrowItem` does not override these methods. |
| 7.4 | Native config screen (port UX) | In-game editor for all 5 `Configuration` options | `done` | `config_screen.blood` (`kit_vanilla`, `0px` radius, `[-]`/`[digits]`/`[+]`, two-step `Escape`, notched slider, square toggles, hover tooltips, `Reset`/`Cancel`/`Done`). Verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |

## 8. Keybinds

None in upstream (`0`).

## 9. Commands

| # | Command | Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 9.1 | `/xptome [status\|config\|get\|set\|reset\|reload\|help]` | Read: any player (`perm 0+`). Mutate (`set`/`reset`/`reload`): `perm_level >= 2`. `<= 256` B cap. | `done` | `commands.blood` + `hooks.blood`. Note: private per-player chat feedback and Brigadier autocomplete await shared core gaps (`GAP-RCH-10`, `GAP-TOP-13`). |

## 10. Config

| # | Key (`config/xptome.bcfg`) | Type | Default | Range | Status |
| --- | --- | --- | --- | --- | --- |
| 10.1 | `max_xp` | `i32` | `1395` | `1..=2147483647` | `done` |
| 10.2 | `retrieval_percentage` | `f64` | `1.0` | `0.0..=1.0` | `done` |
| 10.3 | `retrieve_xp_orbs` | `bool` | `false` | `true`/`false` | `done` (runtime orb spawn blocked by `GAP-XPT-04`) |
| 10.4 | `retrieve_until_next_level` | `bool` | `false` | `true`/`false` | `done` |
| 10.5 | `store_until_previous_level` | `bool` | `false` | `true`/`false` | `done` |

## 11. Networking

| # | Channel | Direction | Payload | Status |
| --- | --- | --- | --- | --- |
| 11.1 | `xptome:config_sync` | S2C | 20 B (`"XPTC"`, `ver=1`, `flags:u16`, `max_xp:i32`, `pct_bits:u64`) | `done` |

## 12. Visuals and Rendering

| # | Asset / Behavior | Status | Notes |
| --- | --- | --- | --- |
| 12.1 | `assets/xpbook/items/{xp_tome,xp_book}.json` | `done` | `26.4.1` `minecraft:model` definitions. |
| 12.2 | `assets/xpbook/models/item/{xp_tome,xp_book}.json` | `done` | `minecraft:item/generated`, `layer0: xpbook:item/xp_book`. |
| 12.3 | `assets/xpbook/textures/item/xp_book.png` & `icon.png` | `done` | Clean-room original MIT pixel art replacing Mojang-derived upstream recolor (`THIRD_PARTY_NOTICES.md`). |
| 12.4 | Conditional enchantment glint (`isFoil`: `stored_xp > 0`) | `blocked:GAP-XPT-03` | Works live on all mod-written `xp_tome` stacks via `minecraft:enchantment_glint_override` (`[0x01, 0x01]`). Dynamic `MarrowItem.isFoil` is still needed for `/give`-spawned `xp_tome` stacks lacking `enchantment_glint_override` and for `xp_book[max_damage=1395,damage=1395]`. |

## 13. Audio

| # | Event | Category | Volume / Pitch | Status |
| --- | --- | --- | --- | --- |
| 13.1 | `minecraft:entity.experience_orb.pickup` (store) | `PLAYERS` | `0.1` / `(r1 - r2) * 0.35 + 0.9` | `done` |
| 13.2 | `minecraft:entity.player.levelup` (direct retrieve) | `PLAYERS` | `min(1.0, lvl / 30.0) * 0.75` / `1.0` | `done` |
| 13.3 | `minecraft:entity.chicken.egg` (legacy `xp_book` convert) | `PLAYERS` | `1.0` / `1.0` | `done` |

Verified silently on `26.4.1` with `ALSOFT_DRIVERS=wave` + `ALSOFT_CONF`: `10.78 s`, `mean_volume: -39.4 dB`, `max_volume: -10.2 dB`.

## 14. Localization

All 16 upstream translation files (`bg_bg`, `de_de`, `en_us`, `es_ar`, `es_cl`, `es_ec`, `es_uy`, `es_ve`, `fr_fr`, `it_ch`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`) are included and packed (`mloc2=107`, 16 locales). Status: `done`.

## 15. Cross-Mod and Vanilla Interop

| # | Surface | Status | Notes |
| --- | --- | --- | --- |
| 15.1 | Vanilla Chiseled Bookshelf, Chest, Crafter, ItemEntity drop/pickup | `done` | All 4 verified live on `26.4.1` plus save/reload persistence. |
| 15.2 | `#c:ender_pearls` conventional tag | `done` | Auto-provided by Marrow `c_tags.blood`. |
| 15.3 | HUD exclusion rect on config screen | `done` | Published by `kit_vanilla.container_panel_sdk`. |

## 16. Security and Conservation Invariants

| # | Invariant | Status | Notes |
| --- | --- | --- | --- |
| 16.1 | True XP from `(experienceLevel, experienceProgress)` (ignores drifting `totalExperience`) | `done` | Tested in `SimHost` (lvl 27 with stale `totalExperience=1395` stores `1089`). Note `world.blood:3416` optimistic mirror drift is tracked in `GAP-XPT-05`. |
| 16.2 | Strict conservation (`player_xp + tome_xp` never increases; exact at `pct == 1.0`) | `blocked:GAP-XPT-05` | Planner passes 2,000-step randomized fuzz test across `0..=i32::MAX`; live host `Player.giveExperiencePoints` needs exact integer math (`GAP-XPT-05`). |
| 16.3 | Overflow, `count > 1`, dead/spectator, partial-drain tax-bypass, and `i32::MAX` headroom guards | `done` | Intentional hardening over upstream: `i64` math, `actuallyRemoved < xpToRetrieve` applies `retrieval_percentage` on partial drain, and direct retrieval caps to `i32::MAX - player_xp` so XP is never voided. |
| 16.4 | Lossless sibling component preservation | `blocked:GAP-XPT-02` | Blood-interned `MCP1`, sibling `custom_data` keys, and plain `custom_name` are preserved; styled `custom_name`, `lore`, `repair_cost`, `tooltip_display`, and arbitrary JVM-originated `MCP1` entries await `GAP-XPT-02`. |
| 16.5 | Fail-closed parsing (`XPTM0001`, SNBT, `CUSTOM_DATA_TOO_LARGE`, S2C sync, commands) | `done` | Verified in `tests.blood` and live E2E. |
| 16.6 | Zero ghost screens on world load/shutdown | `done` | Session UI cleared on `.Loaded`, `.Absent`, `.Failed`, and `on_shutdown`; verified live on reload. |
