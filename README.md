# Hunter × Hunter: Kindan no Hihou (Game Boy Color) – English patch

English fan translation patch for the Japanese Game Boy Color game *Hunter × Hunter: Kindan no Hihou*.
No game data is included: you need your own copy of the Japanese ROM.

## Patches

Pick **one** patch. Each one already contains the full translation, so don't stack them.

| Patch | What it does | Result CRC32 |
|---|---|---|
| `HxH_Kindan_no_Hihou_English_v1.5.ips` | English translation | `F5E50451` |
| `HxH_Kindan_no_Hihou_English_v1.5_AB_swap_v2.ips` | Translation + A/B swap in gameplay (A jumps) | `D5209D13` |
| `HxH_Kindan_no_Hihou_English_v1.5_ABswap_v2_InfHPAP_v2.ips` | Translation + A/B swap + infinite HP and AP | `2ABDD7DA` |

## Apply to

| | |
|---|---|
| File | `Hunter X Hunter - Kindan no Hihou (Japan).gbc` |
| CRC32 | `D23C6A75` |
| SHA-1 | `ef131fb2752b8ff996bf1aaaebd22887e380aa31` |

The patched ROM is 2 MB (the original is 1 MB); the patch expands it.

Result SHA-1:

- v1.5: `f543c8a13be775877663c1a934aa9624ceb1ed20`
- v1.5 A/B swap: `bd45458f0c77d998899a9da38543c95a243b9e1d`
- v1.5 A/B swap + infinite HP/AP: `afe3aacddbb2709bf4cd0f02d031df95d04a4df9`

Use any IPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Floating IPS or Lunar IPS.

## Notes on the extras

- **A/B swap:** only applies during gameplay, where A becomes jump. Menus keep the original controls (B closes a menu).
- **Infinite HP/AP:** the party's HP and AP are refilled to their maximum every frame.

## v1.5

- Added a real Q to the font. Q used to share the O graphic, so "QUIT" read as "OUIT" in shop menus and anywhere else a Q appeared.

## v1.4

- Nen screen: "ネンLV" → "NEN LV", "しょうひAP" → "AP COST"
- Save prompt: "セーブしますか? はい / いいえ" → "SAVE? YES / NO"
- Trade prompt: "こうかんしますかな?" → "TRADE?"
- A/B swap and infinite HP/AP patches rebuilt on top of the new translation.

## Credits

Built on the English v1.3 patch. v1.4/v1.5 fixes, A/B swap and cheat patches: Tr3ss-26.
Fan translation, not affiliated with the game's rights holders.
