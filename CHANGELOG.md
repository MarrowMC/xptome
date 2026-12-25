# Changelog

All notable changes to this unofficial Marrow port of XP Tome are recorded here.

## 2026-12-26 v0.0.3

### Highlights

- **Mod Menu Integration and Configure Button**: XP Tome now displays its icon, description, credits, links, and `xpbook` namespace in Mod Menu, and opens its native config screen directly from Mod Menu's Configure button on both the title screen and pause menu. ([#3](https://github.com/MarrowMC/xptome/pull/3))
- **Brigadier `/xptome` Command Suggestions**: Typing `/xptome` in chat now registers and autocompletes `config`, `status`, `help`, `get`, `set`, `reload`, and `reset` along with all five config keys and typed value arguments. ([#3](https://github.com/MarrowMC/xptome/pull/3))

### Visuals, UI & Config

#### Improvements

- Added `MCAT` metadata to `marrow.blood` (`description`, `icon: "assets/xpbook/icon.png"`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces: ["xpbook"]`, `has_config_screen: true`, and `update_checker: true`) while keeping `include_c_tags: true`. ([#3](https://github.com/MarrowMC/xptome/pull/3))
- Subscribed `.ScreenLifecycle` (`on_screen_lifecycle`) to handle `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` (`SCREEN_FLAG_ALLOW_OVER_MENU | SCREEN_FLAG_MENU_BG`, plus `SCREEN_FLAG_PAUSE` when `SCREEN_EV_IN_WORLD` is set) and clean up session UI state on `SCREEN_EVENT_CLOSE`, guarding `on_client_tick` and `on_hud_2d` with `Ui.is_screen_suspended()`. ([#3](https://github.com/MarrowMC/xptome/pull/3))
- Declared the `/xptome` `commands:` tree in `marrow.blood` with `perm_level: 2` on `set`, `reload`, and `reset`. ([#3](https://github.com/MarrowMC/xptome/pull/3))

**Full Changelog**: https://github.com/MarrowMC/xptome/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Standalone Recipe Tag Bundling**: XP Tome now declares `include_c_tags: true` in `marrow.blood`, so standalone builds and registry `.clot` packs always bundle `#c:ender_pearls` for the crafting recipe and unlock advancement without extra CLI flags. ([#2](https://github.com/MarrowMC/xptome/pull/2))

### Gameplay & Content

#### Bug fixes

- Added `include_c_tags: true` to `marrow.blood` so `marrow fuse` automatically includes Marrow's 320 built-in conventional `c:*` tags (including `#c:ender_pearls` used by `data/xpbook/recipe/xp_tome.json` and `data/xpbook/advancement/recipes/misc/xp_tome.json`) without passing `--include-c-tags`. ([#2](https://github.com/MarrowMC/xptome/pull/2))
- Bumped the manifest version to `0.0.2` and minimum SDK constraint to `^0.3.8` for Marrow `v0.3.8+` / `v0.3.9` compatibility. ([#2](https://github.com/MarrowMC/xptome/pull/2))

**Full Changelog**: https://github.com/MarrowMC/xptome/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Exact XP Storage and Retrieval**: Craft an XP Tome (`xpbook:xp_tome`) from 1 book and 4 ender pearls (`#c:ender_pearls`), sneak + right-click to store XP (default `1395`, level 30), and right-click to retrieve it in main hand or offhand with exact 64-bit integer math and zero level-boundary drift or duplication above `2^24`. ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1), [#1](https://github.com/MarrowMC/xptome/pull/1))
- **Always-Visible HSV Fill Bar and Dynamic Glint**: Every XP Tome displays a native 13 px red-to-yellow-to-green fill bar (including at `0` and full) and shimmers with an enchantment glint whenever stored XP is above `0`, including `/give`-spawned stacks. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- **Dynamic Localized Tooltips**: Hovering an XP Tome or legacy `xpbook:xp_book` in any screen shows live usage hints, the aqua `Creates XP orbs` indicator, and green/yellow/red `stored/max XP stored` counts across all 16 upstream locales while honoring `minecraft:tooltip_display` and never baking static `minecraft:lore`. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- **XP Orb Retrieval for Mending**: Turn on `retrieve_xp_orbs` in `/xptome config` or per stack to spawn real experience orbs via `WorldWrite.spawn_xp_orb` and repair Mending gear directly from your tome. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- **Native Config Screen and `/xptome` Commands**: Configure `max_xp`, `retrieval_percentage`, `retrieve_xp_orbs`, `retrieve_until_next_level`, and `store_until_previous_level` in `config/xptome.bcfg`, through the pixel-native `/xptome config` screen, or with `/xptome` commands (op level 2 for writes), synced from server to client. ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1), [#1](https://github.com/MarrowMC/xptome/pull/1))

### Gameplay & Content

#### Improvements

- Registered `xpbook:xp_tome` and hidden legacy `xpbook:xp_book` under the exact upstream `xpbook` namespace, with the shaped `#c:ender_pearls` recipe, recipe-unlock advancement, `minecraft:bookshelf_books` tag (Chiseled Bookshelf support), and all 16 upstream translations plus the `xpbook.tooltip.3` alias in `en_us.json`. ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1))
- Placed `xpbook:xp_tome` in both vanilla `Functional Blocks` (immediately after `minecraft:enchanting_table`) and `Ingredients` (immediately after `minecraft:book`) via `MITD` anchored tab placements, with no extra fallback creative tab. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Blocked both `xpbook:xp_tome` and `xpbook:xp_book` in either input slot of vanilla anvils via `ITEM_NO_ANVIL`, matching upstream `XPTome.onAnvilUpdate`. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Wired `retrieve_xp_orbs` to `WorldWrite.spawn_xp_orb` (`ExperienceOrb.award`) with slot rollback on rejection and no duplicate `PLAYER_LEVELUP` sound, matching upstream. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Switched item component updates to `WorldRead.component_read` and synchronous `WorldWrite.component_merge`, losslessly preserving styled custom names, styled lore, enchantments, explicit `minecraft:enchantment_glint_override`, and sibling `minecraft:custom_data` keys across store, retrieve, and legacy `xpbook:xp_book` conversion (stripping `damage`/`max_damage` on conversion) while removing the obsolete `XPTM0001` `.msav` cache and `ServerTick`/`WorldSave` hooks. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Added server-side `SoundSource.PLAYERS` audio for storing (`entity.experience_orb.pickup`), direct retrieval (`entity.player.levelup` scaled by level), and legacy conversion (`entity.chicken.egg`). ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1))

#### Bug fixes

- Guarded XP math against `i32` overflow, drifting `Player.totalExperience`, `count != 1` stacks, dead/spectator callers, `i32::MAX` retrieval headroom loss, and the upstream `retrieve_until_next_level` partial-drain tax bypass. ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1))
- Ignored non-`use` `HOOK_ITEM_ACTION` sub-event flags (`EV_FLAG_ENTITY_INTERACT`, `EV_FLAG_ITEM_FINISH_USE`, `EV_FLAG_ITEM_USE_TICK`, `EV_FLAG_ITEM_RELEASE_USE`, `EV_FLAG_USE_FIRST`, `EV_FLAG_ITEM_STACK_ON_ME`, `EV_FLAG_ITEM_STACK_ON_OTHER`) and block-targeted `useOn` so inventory slot clicks and interactive blocks never trigger XP transfers. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Removed static `ITEM_GLINT` from `xpbook:xp_book` in favor of `MITD` `BAR_FLAG_FOIL_WHEN_POSITIVE | BAR_FLAG_USE_DAMAGE_REMAINING` so depleted legacy books (`damage >= 1395`) do not glint. ([#1](https://github.com/MarrowMC/xptome/pull/1))

### Visuals, UI & Config

#### Improvements

- Replaced the Mojang-derived upstream `xp_book.png` and `icon.png` with original clean-room MIT pixel art (`16x16` item texture and `256x256` icon; see `THIRD_PARTY_NOTICES.md`). ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1))
- Wired declarative `MITD` fill bar (`BAR_VIS_ALWAYS`, `BAR_COLOR_HSV_DURABILITY`, `BAR_FLAG_FOIL_WHEN_POSITIVE`) plus a 5-byte `marrow:bar` override when a non-default `max_xp` config is active on a non-overridden tome. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Wired `on_item_tooltip` (`HOOK_ITEM_TOOLTIP`) with `TOOLTIP_STYLE_AFTER_TITLE` and `minecraft:tooltip_display` (`hide_tooltip` and `hidden_components`) support. ([#1](https://github.com/MarrowMC/xptome/pull/1))
- Added the native `kit_vanilla` `/xptome config` screen (editable `Max XP` field with level-step `[-]`/`[+]` buttons and two-step `Escape`, notched `Retrieval %` slider, square toggles, hover tooltips, `Reset`/`Cancel`/`Done`), validated 20-byte `xptome:config_sync` S2C sync, and direct in-game `/xptome` replies via `WorldWrite.send_player_message`. ([`ca3c7ac`](https://github.com/MarrowMC/xptome/commit/ca3c7ac5bc5e4fcc7a42067503006df4c8322be1), [#1](https://github.com/MarrowMC/xptome/pull/1))

**Note:** Unofficial Marrow port of [bl4ckscor3/XP-Tome](https://github.com/bl4ckscor3/XP-Tome) `v2.5.2` (`MIT`), not made by, endorsed by, or affiliated with `bl4ckscor3`, Open Mods, or Mojang Studios. Original mod by `bl4ckscor3` (see `THIRD_PARTY_NOTICES.md`). Requires Marrow `v0.3.7+` (`snap-259ac118`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`).

**Full Changelog**: https://github.com/MarrowMC/xptome/commits/v0.0.1
