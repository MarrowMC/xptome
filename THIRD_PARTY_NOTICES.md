# Third-Party Notices and Asset Provenance

This repository (`MarrowMC/xptome`) is an **unofficial Marrow port** of **XP Tome** written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with `bl4ckscor3`, Open Mods, or Mojang Studios.

## 1. Upstream: XP Tome

- **Repository:** https://github.com/bl4ckscor3/XP-Tome
- **Branch / Version:** `26.4` (`2.5.2`, targeting Minecraft `26.4.1`)
- **Pinned commit SHA:** `8d40bd47469501112bf83ef80b6b5e6f35114265` (2026-12-24)
- **Author / Copyright:** Copyright (c) 2026 bl4ckscor3
- **License:** MIT License (verbatim copy in `LICENSE-UPSTREAM`)
- **Upstream `LICENSE` git blob SHA:** `f7fcf008010bf319c5adce721363805bb8096d96`
- **Upstream `LICENSE` SHA-256:** `3CB8F31C7A8EB4C17DF1E0FA5F7D48BE9A3B4471339123466F32D0402FB72AD3`
- **Included upstream resources (MIT):**
  - `assets/xpbook/items/{xp_book,xp_tome}.json`
  - `assets/xpbook/models/item/{xp_book,xp_tome}.json` (normalized to `minecraft:item/generated`)
  - `assets/xpbook/lang/*.json` (all 16 upstream translation files: `bg_bg`, `de_de`, `en_us`, `es_ar`, `es_cl`, `es_ec`, `es_uy`, `es_ve`, `fr_fr`, `it_ch`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`; `en_us.json` also adds the missing `xpbook.tooltip.3` alias for legacy `xpbook:xp_book` and config-screen labels)
  - `data/xpbook/recipe/xp_tome.json`
  - `data/xpbook/advancement/recipes/misc/xp_tome.json`
  - `data/minecraft/tags/item/bookshelf_books.json`
- **Code:** All `.blood` files are clean-room Blood implementations written from scratch for Marrow. No upstream Java, Mixin, Gradle, or binary files are included.

## 2. Excluded Upstream Assets (Mojang-Derived Art)

During the Phase 0 license and asset audit, both upstream PNG files were compared pixel-by-pixel against Mojang's `assets/minecraft/textures/item/book.png` inside Minecraft's `programmer_art.zip` resource pack (and `26.4.1` default `book.png`):

| Excluded upstream file | SHA-256 | Reason | Replacement |
| --- | --- | --- | --- |
| `common/src/main/resources/assets/xpbook/textures/item/xp_book.png` | `09102E2D2ABB113D558BFC9BE3055F620C9A40DEE1BE35F584BC16A9FD217467` | `256/256` identical alpha mask and `28/154` bit-identical opaque RGBA page pixels compared to Mojang `programmer_art` `book.png` (purple-recolored cover). | Original clean-room `16x16` MIT pixel-art texture at `assets/xpbook/textures/item/xp_book.png` (distinct upright 3/4 purple grimoire silhouette, gold trim/clasp, warm parchment pages, and glowing lime XP emblem; `0` identical opaque pixels with either Mojang `book.png`). |
| `common/src/main/resources/assets/xpbook/icon.png` | `9555775C39B9B419852EA7B8B45B4F5EF3239D06D127F149D075251A186069C5` | Nearest-neighbor upscale of the excluded `xp_book.png`. | Original clean-room `256x256` nearest-neighbor upscale of the replacement `xp_book.png` at `assets/xpbook/icon.png` (MIT). |

No other nested license, credit, sound, or font files exist in the pinned upstream tree.

## 3. Open Mods (`EnchantmentUtils` XP Formula Reference)

Upstream `common/src/main/java/bl4ckscor3/mod/xptome/openmods/utils/EnchantmentUtils.java` carries the following MIT notice, preserved here for attribution of the XP level/point formulas referenced by `xp_math.blood`:

```text
The MIT License (MIT)

Copyright (c) 2013 Open Mods

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
