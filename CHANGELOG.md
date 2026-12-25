# Changelog

All notable changes to `MarrowMC/xptome` are documented here.

## Unreleased

### Highlights

- Initial clean-room Blood port of `bl4ckscor3/XP-Tome` `v2.5.2` (`8d40bd47469501112bf83ef80b6b5e6f35114265`) for standalone vanilla Minecraft `26.4.1` (resource namespace `xpbook`). Release tag `v0.0.1` is held pending Marrow core gaps `GAP-XPT-01` through `GAP-XPT-07`.

### Gameplay & Content

#### Improvements

- Registered `xpbook:xp_tome` (in vanilla `minecraft:functional_blocks`) and hidden legacy `xpbook:xp_book` conversion item.
- Added shaped `xpbook:xp_tome` recipe (`#c:ender_pearls` + `minecraft:book`), recipe unlock advancement, `minecraft:bookshelf_books` tag, and all 16 upstream translations.
- Replaced the Mojang-derived upstream `xp_book.png` and `icon.png` with original clean-room MIT pixel art.
- Implemented overflow-safe `i64` XP math from `(experienceLevel, experienceProgress)`, strict conservation guards, canonical `minecraft:custom_data` / `MCP1` encoding with conditional `minecraft:enchantment_glint_override`, checksummed `XPTM0001` persistence, and server-side `SoundSource.PLAYERS` audio.
- Added all 5 upstream config options in `config/xptome.bcfg`, validated S2C config sync, `/xptome` commands with `perm_level >= 2` checks, and a native `kit_vanilla` config screen.
