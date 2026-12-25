# XP Tome Parity Manifest (`PARITY.md`)

- **Marrow mod ID / repo / package:** `xptome` (`https://github.com/MarrowMC/xptome`)
- **Minecraft resource namespace:** `xpbook` (exact upstream namespace; `ns != mod.id`)
- **Upstream:** `https://github.com/bl4ckscor3/XP-Tome` (branch `26.4`, version `2.5.2`, commit `8d40bd47469501112bf83ef80b6b5e6f35114265`, MIT)
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM)
- **Verified Marrow snapshot:** `snap-259ac118` (`marrow 0.3.7`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`)
- **Overall status:** **`100%` `SHIPPED`** (`0` pending, `0` blocked, `0` stubs)

## Summary Counts

| Surface | Upstream count | Done | Blocked | Notes |
| --- | ---: | ---: | ---: | --- |
| Blocks | 0 | 0 | 0 | None upstream |
| Items | 2 | 2 | 0 | `xpbook:xp_tome`, deprecated `xpbook:xp_book` |
| Data components | 6 | 6 | 0 | Canonical sorted `minecraft:custom_data` (`xpbook:*`) + lossless `MCP1` |
| Creative tabs | 2 (vanilla) | 2 | 0 | `functional_blocks` (after `enchanting_table`) & `ingredients` (after `book`) |
| Recipes | 1 | 1 | 0 | `xpbook:xp_tome` shaped with `#c:ender_pearls` |
| Tags & advancements | 2 | 2 | 0 | `minecraft:bookshelf_books`, `xpbook:recipes/misc/xp_tome` |
| Entities / effects / fluids / particles | 0 | 0 | 0 | Spawns vanilla `ExperienceOrb` via `WorldWrite.spawn_xp_orb` |
| Tooltips | 2 | 2 | 0 | Live `HOOK_ITEM_TOOLTIP` + `TooltipDisplay`, zero baked `minecraft:lore` |
| Item fill bar & glint | 2 | 2 | 0 | Declarative `MITD` (`BAR_VIS_ALWAYS`, HSV, dynamic `isFoil`) + `marrow:bar` |
| Keybinds | 0 | 0 | 0 | None upstream |
| Commands | 0 (+1 port) | 1 | 0 | `/xptome` status/get/set/reset/reload/config/help with in-game replies |
| Config options | 5 | 5 | 0 | `config/xptome.bcfg` + native `kit_vanilla` config screen |
| Networking | 0 (+1 port) | 1 | 0 | `xptome:config_sync` S2C (20 B, validated) |
| Visuals / textures / models | 6 | 6 | 0 | Clean-room MIT `xp_book.png` & `icon.png` (see `THIRD_PARTY_NOTICES.md`) |
| Audio | 3 (vanilla events) | 3 | 0 | Verified via silent OpenAL Soft WAV (`-10.7 dB` E2E, `-8.4 dB` demo) |
| Localization | 16 locales | 16 | 0 | Plus `xpbook.tooltip.3` alias & config labels in `en_us.json` |

## 1. Blocks

None in upstream (`0`).

## 2. Items & Data Components

| # | Feature | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 2.1 | `xpbook:xp_tome` registration | `stacksTo(1)`, non-damageable, `Rarity.COMMON`, non-enchantable | `done` | `defs.blood`; verified live on `26.4.1`. |
| 2.2 | `xpbook:xp_book` (deprecated legacy) | `stacksTo(1)`, hidden from creative tabs, `MAX_STORAGE = 1395`, `use()` converts to `xpbook:xp_tome` with `1395 - damage` XP | `done` | `CREATIVE_TAB_HIDDEN`; strips `damage`/`max_damage` and preserves siblings (`CHECK_LEGACY_SIBLINGS_OK`, `CHECK_LEGACY_DEPLETED_OK`). |
| 2.3 | `XPTomeItem.use` store (sneak + RMB) | Stores all player XP (or 1 level / remainder when `store_until_previous_level`), passes if `count > 1`, `stored >= max_xp`, or `xpToStore == 0` | `done` | Live-verified (`CHECK_STORE_1395_OK`, `CHECK_TWO_TOMES_PARTIAL_OK`, `CHECK_STORE_PREV_OK`, `CHECK_OFFHAND_OK`). |
| 2.4 | `XPTomeItem.use` direct retrieve (RMB) | Retrieves all (`ceil(stored * pct)`) or until next level (`floor(want / pct)`), passes if `count > 1` or `stored == 0` | `done` | Exact 64-bit integer `CMD_PLAYER_XP` (Marrow `#530`): `CHECK_RETRIEVE_LVL30_OK`, `CHECK_LVL20_EXACT_OK` (`550` -> exact lvl `20`), `CHECK_20M_RETRIEVE_EXACT_OK`, `CHECK_20M_NO_DUPE_OK`, `CHECK_RETRIEVAL_PCT_75_OK`, `CHECK_RETRIEVE_NEXT_OK`. |
| 2.5 | `XPTomeItem.use` orb retrieve (`retrieve_xp_orbs`) | Spawns `ExperienceOrb` at player position with `amount`, skips `PLAYER_LEVELUP` sound | `done` | Wired via `WorldWrite.spawn_xp_orb` (Marrow `#501`, `ExperienceOrb.award`) with slot rollback on failure. Live-verified: `CHECK_ORBS_SPAWNED_OK`, `CHECK_ORBS_EXACT_160_OK`, `CHECK_ORBS_RESTORE_160_OK`, `CHECK_ORBS_MENDING_OK`. |
| 2.6 | `xpbook:*` per-stack components (6) | `stored_xp` (`>=0`), `max_xp` (`>=1`), `retrieval_percentage` (`0..=1`), `retrieve_xp_orbs` (unit/bool), `retrieve_until_next_level` (unit/bool), `store_until_previous_level` (unit/bool) | `done` | Stored in canonical sorted `minecraft:custom_data` NBT (`tome_data.blood`), read/written via `WorldRead.component_read` and synchronous `WorldWrite.component_merge` (Marrow `#473`). Accepts both `TAG_Byte` and `Unit` `{}` for boolean flags. |
| 2.7 | Legacy `xp` NBT migration | `ItemStackComponentizationFixMixin` moves `tag.xp` -> `xpbook:stored_xp` | `done` | `decode_tome_from_nbt_doc` reads legacy `xp` when `xpbook:stored_xp` is absent and removes `xp` on write. |
| 2.8 | `use` vs `useOn` & hand priority | Overrides `use` only (not `useOn`); main-hand and offhand supported | `done` | `on_item_action` ignores `ev.face <= 5` and all non-`use` `EV_FLAG_*` bits (entity-interact, continuous-use, `useFirst`, slot-stacking); calls `Core.cancel_event()` when handled. |
| 2.9 | Anvil blocking | Fabric `AnvilMenuMixin` cancels `AnvilMenu.createResult` if left or right is `xp_tome` or `xp_book`; NeoForge sets `isCombineRepairable() -> false` | `done` | `content.ITEM_NO_ANVIL` (Marrow `#530`) on both items; live-verified for rename and enchanted-book combine (`CHECK_ANVIL_VETO_OK`, `13_anvil_veto_rename_720p.png`, `14_anvil_veto_combine_720p.png`). |

## 3. Creative Tabs

| # | Tab | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 3.1 | `minecraft:functional_blocks` | `xpbook:xp_tome` after `minecraft:enchanting_table` (`PARENT_AND_SEARCH_TABS`) | `done` | `MITD` `add_item_tab_placement` (Marrow `#530`); visually verified in `02_creative_functional_720p.png` (between Enchanting Table and End Crystal). |
| 3.2 | `minecraft:ingredients` | `xpbook:xp_tome` after `minecraft:book` (`PARENT_AND_SEARCH_TABS`) | `done` | `MITD` `add_item_tab_placement`; visually verified in `03_creative_ingredients_720p.png` (between Book and Firework Star) and `01_creative_search_720p.png` (both tabs listed, no stray fallback tab). |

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

None registered upstream (`0`). Vanilla `ExperienceOrb` spawning is verified under row `2.5`.

## 7. GUIs, HUDs, and Tooltips

| # | Feature | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 7.1 | `xpbook:xp_tome` hover tooltip | Store hint (gray), retrieve hint (gray), optional `Creates XP orbs` (aqua), `stored/max XP stored` (green `<90%`, yellow `>=90%`, red `>=100%`), honoring `TooltipDisplay` | `done` | Live `on_item_tooltip` (`HOOK_ITEM_TOOLTIP`, Marrow `#532`) with `TOOLTIP_STYLE_AFTER_TITLE`; honors `hide_tooltip` (except Creative) and `hidden_components` (`minecraft:custom_data` and `xpbook:*`). Verified in `05..08`, `10`, `11`, `18`. |
| 7.2 | `xpbook:xp_book` hover tooltip | `stored/1395 XP stored` (gray) | `done` | Reads `damage` via `WorldRead.item_details_for`; uses `xpbook.tooltip.stored_xp` (and aliases `xpbook.tooltip.3` in `en_us.json`). Verified in `09_tooltip_legacy_book_720p.png` (`895/1395 XP stored`). |
| 7.3 | Custom XP fill bar | `isBarVisible() = true` (always), `getBarWidth() = floor(13 * stored / max)` (clamped `0..13`), `getBarColor() = hsvToRgb(f / 3, 1, 1)` | `done` | Declarative `MITD` `set_item_bar` (`BAR_VIS_ALWAYS`, `BAR_COLOR_HSV_DURABILITY`) plus `marrow:bar` when `cfg.max_xp != 1395` on non-overridden non-empty stacks. Verified at 0%, 25%, 50%, 92%, 100% in `04_hsv_bars_hotbar_720p.png` and `crops/hsv_bars_4x.png`. |
| 7.4 | Native config screen (port UX) | In-game editor for all 5 `Configuration` options | `done` | `config_screen.blood` (`kit_vanilla`, `0px` radius, `[-]`/`[digits]`/`[+]`, two-step `Escape`, notched slider, square toggles, hover tooltips, `Reset`/`Cancel`/`Done`). Verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |

## 8. Keybinds

None in upstream (`0`).

## 9. Commands

| # | Command | Spec | Status | Notes |
| --- | --- | --- | --- | --- |
| 9.1 | `/xptome [status\|config\|get\|set\|reset\|reload\|help]` | Read: any player (`perm 0+`). Mutate (`set`/`reset`/`reload`): `perm_level >= 2`. `<= 256` B cap. | `done` | Replies directly to the caller via `WorldWrite.send_player_message` (`MSG_KIND_SYSTEM`) and `Core.log`. Optional Brigadier tab-completion and Mod Menu `OPEN_CONFIG` integration are planned for a future `v0.0.2` polish pass. |

## 10. Config

| # | Key (`config/xptome.bcfg`) | Type | Default | Range | Status |
| --- | --- | --- | --- | --- | --- |
| 10.1 | `max_xp` | `i32` | `1395` | `1..=2147483647` | `done` |
| 10.2 | `retrieval_percentage` | `f64` | `1.0` | `0.0..=1.0` | `done` |
| 10.3 | `retrieve_xp_orbs` | `bool` | `false` | `true`/`false` | `done` |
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
| 12.4 | Conditional enchantment glint (`isFoil`: `stored_xp > 0`) | `done` | `MITD` `BAR_FLAG_FOIL_WHEN_POSITIVE` on `xp_tome` (works on `/give` stacks without `enchantment_glint_override`, preserves explicit user overrides) and `BAR_FLAG_FOIL_WHEN_POSITIVE \| BAR_FLAG_USE_DAMAGE_REMAINING` on `xp_book` (depleted `damage=1395` does not glint; verified in `crops/hsv_bars_4x.png` slot 7). |

## 13. Audio

| # | Event | Category | Volume / Pitch | Status |
| --- | --- | --- | --- | --- |
| 13.1 | `minecraft:entity.experience_orb.pickup` (store) | `PLAYERS` | `0.1` / `(r1 - r2) * 0.35 + 0.9` | `done` |
| 13.2 | `minecraft:entity.player.levelup` (direct retrieve) | `PLAYERS` | `min(1.0, lvl / 30.0) * 0.75` / `1.0` | `done` |
| 13.3 | `minecraft:entity.chicken.egg` (legacy `xp_book` convert) | `PLAYERS` | `1.0` / `1.0` | `done` |

Verified silently on `26.4.1` with `ALSOFT_DRIVERS=wave` (`mc-driver --audio-wav` automatic `ALSOFT_CONF`): `02_ultrawide_reload` `12.54 s` (`mean_volume: -40.7 dB`, `max_volume: -10.7 dB`); `xptome-demo.webm` trimmed track `24.81 s` (`mean_volume: -42.7 dB`, `max_volume: -8.4 dB`, muxed as Opus `96k`).

## 14. Localization

All 16 upstream translation files (`bg_bg`, `de_de`, `en_us`, `es_ar`, `es_cl`, `es_ec`, `es_uy`, `es_ve`, `fr_fr`, `it_ch`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`) are included and packed (`mloc2=107`, 16 locales). Status: `done`.

## 15. Cross-Mod and Vanilla Interop

| # | Surface | Status | Notes |
| --- | --- | --- | --- |
| 15.1 | Vanilla Chiseled Bookshelf, Chest, Crafter, Anvil, Mending, ItemEntity drop/pickup | `done` | All verified live on `26.4.1` plus save/reload persistence. |
| 15.2 | `#c:ender_pearls` conventional tag | `done` | Auto-provided by Marrow `c_tags.blood`. |
| 15.3 | HUD exclusion rect on config screen | `done` | Published by `kit_vanilla.container_panel_sdk`. |

## 16. Security and Conservation Invariants

| # | Invariant | Status | Notes |
| --- | --- | --- | --- |
| 16.1 | True XP from `(experienceLevel, experienceProgress)` (ignores drifting `totalExperience`) | `done` | Verified in `SimHost` (lvl 27 with stale `totalExperience=1395` stores `1089`, leaving `0`) and live with Marrow `#530` mirror refresh. |
| 16.2 | Strict conservation (`player_xp + tome_xp` never increases; exact at `pct == 1.0`) | `done` | 2,000-step randomized fuzz test across `0..=i32::MAX` plus live `550` -> lvl `20` and `20,000,000` retrieve/store-back (`CHECK_20M_NO_DUPE_OK`). |
| 16.3 | Overflow, `count > 1`, dead/spectator, partial-drain tax-bypass, and `i32::MAX` headroom guards | `done` | Intentional hardening over upstream: `i64` math, `actuallyRemoved < xpToRetrieve` applies `retrieval_percentage` on partial drain, and direct retrieval caps to `i32::MAX - player_xp` so XP is never voided. |
| 16.4 | Lossless sibling component preservation | `done` | Verified live across store, orb retrieve, legacy `xp_book` conversion, and save/reload (`CHECK_SIBLINGS_STORE_OK`, `CHECK_SIBLINGS_RETRIEVE_OK`, `CHECK_LEGACY_SIBLINGS_OK`, `CHECK_RELOAD_STYLED_SIBLINGS_OK`). |
| 16.5 | Fail-closed parsing (`MCP1`, NBT, SNBT, unreadable `meta_id`, S2C sync, commands) | `done` | Verified in `tests.blood` and live E2E. |
| 16.6 | Zero ghost screens on world load/shutdown | `done` | Session UI cleared on `on_world_load` and `on_shutdown`; verified live on reload. |

## Verification Receipts (`snap-259ac118`, `marrow 0.3.7`)

- `marrow check . --strict-wiring`: `0` violations (1 package, 7 edges).
- `marrow test .`: `12/12` passed (`0` failed, `0` refused; includes `@budget(max_heap_allocs: 0)` probe and 2,000-step randomized conservation test).
- `marrow fuse --compile --release`: `0` warnings, `485,824 B`, `mcnt=2`, `c_tags=314`, `mrcp2=1`, `mmdl=2`, `mloc2=107`, `bwin_bytes=365,568`, BLAKE3 verified.
- `tests/e2e/01_full_parity.json` (`1280x720`, `guiScale: 2`, `--strict-input --strict-logs --require-runtime`, `max_unloaded_server_data: 0`): `355/355` checks passed, `26/26` live gameplay assertions, `0` traps, exit `0`.
- `tests/e2e/02_ultrawide_reload.json` (`3440x1440`, `guiScale: 3`, `--world` reload, `--audio-wav`): `56/56` checks passed, `6/6` reload persistence assertions, `0` traps, exit `0`, `max_volume: -10.7 dB`.
- Gameplay demo recording (`xptome-demo.webm`, `1280x720`, `20 fps`, VP9 + Opus, `24.81 s`, `1,783,710 B`, `max_volume: -8.4 dB`): `0` traps, `0` quarantined, exit `0`, 12 extracted keyframes visually inspected.
