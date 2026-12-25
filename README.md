# XP Tome (Unofficial Marrow Port)

An **unofficial Marrow port** of [XP Tome](https://github.com/bl4ckscor3/XP-Tome) (`v2.5.2`, commit `8d40bd47469501112bf83ef80b6b5e6f35114265`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with `bl4ckscor3`, Open Mods, or Mojang Studios. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

> **Status:** `BLOCKED_ON_CORE` (pre-release `v0.0.1` is held until the remaining Marrow core primitives listed in [PARITY.md](PARITY.md) land: `GAP-XPT-01`..`GAP-XPT-07`).

## What It Does

Adds the **XP Tome** (`xpbook:xp_tome`), crafted from 1 book surrounded by 4 ender pearls (`#c:ender_pearls`). It stores up to `1395` XP points (30 levels) by default and keeps the exact upstream `xpbook` resource namespace.

- **Sneak + right-click:** Store XP from your XP bar into the tome (all XP, or at most one level when `store_until_previous_level` is enabled).
- **Right-click:** Retrieve stored XP from the tome (all XP, or enough for your next level when `retrieve_until_next_level` is enabled).
- **Independent stacks:** Each tome stores its own XP in `minecraft:custom_data` across inventory moves, chests, chiseled bookshelves (`#minecraft:bookshelf_books`), drops, and world reloads.
- **Enchantment glint:** Applied automatically via `minecraft:enchantment_glint_override` whenever stored XP is greater than `0`.
- **Legacy conversion:** Right-clicking a deprecated `xpbook:xp_book` converts it into `xpbook:xp_tome` with `1395 - damage` XP stored.
- **Original art:** Ships a clean-room `16x16` MIT texture and `256x256` icon replacing the Mojang-derived upstream book recolor.

## Configuration

Stored in `config/xptome.bcfg` and synced from server to client on join and reload. Open the native in-game config screen with `/xptome config`.

| Key | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `max_xp` | int | `1395` | `1..2147483647` | Maximum XP points stored per tome (1395 = level 30). |
| `retrieval_percentage` | double | `1.0` | `0.0..1.0` | Fraction of stored XP returned on retrieval. |
| `retrieve_xp_orbs` | bool | `false` | `true`/`false` | Spawn retrieved XP as orbs (fails closed pending `GAP-XPT-04`). |
| `retrieve_until_next_level` | bool | `false` | `true`/`false` | Retrieve only enough XP to reach the next level. |
| `store_until_previous_level` | bool | `false` | `true`/`false` | Store only enough XP to reach the previous level. |

## Commands

- `/xptome` or `/xptome status`: Log active config values.
- `/xptome config`: Open the native in-game config screen.
- `/xptome get <key>`: Read one config option.
- `/xptome set <key> <value>`: Update and persist one option (requires op level 2).
- `/xptome reset`: Reset all options to defaults (requires op level 2).
- `/xptome reload`: Reload `config/xptome.bcfg` (requires op level 2).
- `/xptome help`: Show usage.

## Open Marrow Core Gaps

See [PARITY.md](PARITY.md) for the full matrix. Remaining blockers before `v0.0.1`:

- `GAP-XPT-01`: Dynamic item tooltip hook (`HOOK_ITEM_TOOLTIP`) and `TooltipDisplay` visibility.
- `GAP-XPT-02`: Reading JVM-originated `MCP1` component patches for lossless sibling-component preservation (plus optional custom `DataComponentType` registration).
- `GAP-XPT-03`: Custom item fill bar (`isBarVisible`, `getBarWidth`, `getBarColor`) and dynamic `isFoil` on `MarrowItem`.
- `GAP-XPT-04`: `WorldWrite.spawn_xp_orb` for `retrieve_xp_orbs = true`.
- `GAP-XPT-05`: Exact integer `CMD_PLAYER_XP` mutation (avoiding `Player.giveExperiencePoints` `f32` drift and `> 2^24` rounding dupes), optimistic mirror fix, and pre-dispatch player mirror refresh.
- `GAP-XPT-06`: Multi-tab vanilla creative tab membership (`minecraft:ingredients` alongside `minecraft:functional_blocks`) and optional `insertAfter` anchor.
- `GAP-XPT-07`: `AnvilMenu.createResult` veto matching upstream Fabric `XPTome.onAnvilUpdate`.
