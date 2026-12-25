# XP Tome (Unofficial Marrow Port)

An **unofficial Marrow port** of [XP Tome](https://github.com/bl4ckscor3/XP-Tome) (`v2.5.2`, commit `8d40bd47469501112bf83ef80b6b5e6f35114265`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with `bl4ckscor3`, Open Mods, or Mojang Studios. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

![XP Tome in Minecraft 26.4.1](docs/cover.webp)

## Features

Adds the **XP Tome** (`xpbook:xp_tome`), crafted from 1 book surrounded by 4 ender pearls (`#c:ender_pearls`), preserving the exact upstream `xpbook` resource namespace.

- **Store and retrieve XP:** Sneak + right-click to store XP into the tome (default capacity `1395`, equal to 30 levels). Right-click to retrieve it. Works in both main hand and offhand.
- **Exact integer XP math:** Computes true player XP from `(experienceLevel, experienceProgress)` (ignoring vanilla's drifting `totalExperience` after enchanting or anvil use) and transfers via Marrow's exact 64-bit integer XP path with zero level-boundary drift (for example `550` XP restores exact level `20`) and zero duplication above `2^24`.
- **XP orb retrieval for Mending:** Enable `retrieve_xp_orbs` (globally or per stack) to spawn real experience orbs via `ExperienceOrb.award` so Mending gear repairs directly from the tome.
- **Single-level modes and retrieval cost:** Supports `store_until_previous_level`, `retrieve_until_next_level`, and `retrieval_percentage` (`0.0..1.0`), both globally and as per-stack `minecraft:custom_data` overrides.
- **Always-visible HSV fill bar and dynamic glint:** Uses Marrow's declarative `MITD` item display table for the 13 px red-to-yellow-to-green fill bar (always visible, including at `0` and full) and dynamic enchantment glint whenever `stored_xp > 0`, including `/give`-spawned stacks. Non-default `max_xp` writes a matching `marrow:bar` override.
- **Dynamic localized tooltips:** Renders store/retrieve hints, the aqua `Creates XP orbs` line, and color-coded `stored/max XP stored` (green `< 90%`, yellow `>= 90%`, red `>= 100%`) via `HOOK_ITEM_TOOLTIP` across all 16 upstream locales, honoring `minecraft:tooltip_display` without baking static `minecraft:lore`.
- **Lossless component preservation:** Each tome keeps independent XP across inventory moves, chests, chiseled bookshelves (`#minecraft:bookshelf_books`), drops, and world reloads while preserving styled custom names, lore, enchantments, explicit glint overrides, and sibling `minecraft:custom_data` keys.
- **Dual creative tabs and anvil veto:** Placed in `Functional Blocks` (right after Enchanting Table) and `Ingredients` (right after Book). Both `xpbook:xp_tome` and `xpbook:xp_book` are blocked in vanilla anvils (`ITEM_NO_ANVIL`), matching upstream `XPTome.onAnvilUpdate`.
- **Legacy conversion:** Right-clicking a deprecated `xpbook:xp_book` converts it into `xpbook:xp_tome` with `1395 - damage` XP stored, stripping `damage`/`max_damage` while keeping sibling components. Legacy `xp` tags in `minecraft:custom_data` also migrate automatically.
- **Original clean-room art:** Ships an original `16x16` MIT texture and `256x256` icon replacing the Mojang-derived upstream book recolor.

## Configuration

Stored in `config/xptome.bcfg` and synced from server to client on join, config reload, and command updates. Open the native in-game config screen with `/xptome config`.

| Key | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `max_xp` | int | `1395` | `1..2147483647` | Maximum XP points stored per tome (`1395` = level 30). |
| `retrieval_percentage` | double | `1.0` | `0.0..1.0` | Fraction of stored XP returned on retrieval. |
| `retrieve_xp_orbs` | bool | `false` | `true`/`false` | Spawn retrieved XP as orbs (useful for repairing Mending gear). |
| `retrieve_until_next_level` | bool | `false` | `true`/`false` | Retrieve only enough XP to reach the next level. |
| `store_until_previous_level` | bool | `false` | `true`/`false` | Store only enough XP to reach the previous level. |

### Per-Stack Overrides

Individual tomes can override any setting via `minecraft:custom_data` using the upstream `xpbook:*` keys:

```mcfunction
/give @p xpbook:xp_tome[minecraft:custom_data={"xpbook:stored_xp":500,"xpbook:max_xp":5000,"xpbook:retrieval_percentage":0.75d,"xpbook:retrieve_xp_orbs":1b}]
```

## Commands

- `/xptome` or `/xptome status`: Show active config values.
- `/xptome config`: Open the native in-game config screen.
- `/xptome get <key>`: Read one config option.
- `/xptome set <key> <value>`: Update and persist one option (requires op level 2).
- `/xptome reset`: Reset all options to defaults (requires op level 2).
- `/xptome reload`: Reload `config/xptome.bcfg` (requires op level 2).
- `/xptome help`: Show usage.

## Parity & Requirements

- **Minecraft:** `26.4.1` (standalone vanilla, no Forge/NeoForge/Fabric/Quilt).
- **Marrow:** `v0.3.7+` (verified on `snap-259ac118`, `SDK_SCHEMA_HASH = 0xC445AA1F434E8AB4`).
- **Full parity matrix:** See [PARITY.md](PARITY.md) (`100%` complete).
