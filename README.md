# Sony blank image database (a7 II)

Ready-made SD card files for a Sony camera that shows an image database prompt you can't confirm, for example because the centre/OK button is broken:

- "Image Database File not found. Create?"
- "Image Database File error. Recover?"

Copy these files to the card on a computer, and the camera should find a database already in place.

**If your buttons work, you don't need this.** Let the camera create the database, or use MENU > Setup > Recover Image DB.

## Status

| Camera | Result |
|---|---|
| a7 II (ILCE-7M2) | Worked on one camera with a 128 GB card, December 2026 |
| Anything else | Untested |

If you try it on another model, please open an issue with the model, firmware version, card size and result.

## Download

- **Recommended:** `a7ii-card-files.zip` from the [v1.0 release](https://github.com/ckessler2/sony-image-database-rescue/releases/tag/v1.0) (not "Source code"). It is the original zip and contains the real empty folders.
- **Alternative:** the unpacked files in [`card/`](card). Git does not store empty folders, so each one holds a placeholder file called `.gitkeep`. Copy the contents of `card/` to the SD card, then delete every `.gitkeep` from the SD card. This route is untested in a camera.

## How to use it

**This erases the card. Copy your photos off first.**

1. Format the card on a computer with the SD Association's SD Memory Card Formatter (Quick format).
2. Unzip `a7ii-card-files.zip`, or open `card/` if you downloaded the repository.
3. Copy `AVF_INFO`, `DCIM` and `PRIVATE` to the top level of the card, including the empty folders inside `PRIVATE`. If you used `card/`, now delete every `.gitkeep` from the SD card.
4. Check that `AVF_INFO/AVIN0001.INP` and `AVF_INFO/AVIN0001.BNP` are both 33,554,432 bytes.
5. Eject the card properly, then put it in the camera.
6. Take a few test photos, and check on the computer that they saved.
7. Copy the whole card to your computer as a master copy.

If the prompt still appears, delete `PRIVATE/M4ROOT` from the card and try again. That is a guess, not a tested fix.

## Known limits

- **"?" pictures in playback.** The photo database still lists a few photos from the card it came from. The photos themselves are not included.
- **Video is untested.** The video lists are empty and come from an a7 III.
- **Other card sizes are untested.** Only a 128 GB card has been tried. Some Sony cards have database files of a different size.
- Use it at your own risk, and never on a card holding your only copy of anything.

## What's in the card files

The zip and `card/` hold the same files, apart from the `.gitkeep` placeholders in `card/`.

| File | Origin |
|---|---|
| `AVF_INFO/AVIN0001.INP` | a7 II card, from Canister, unchanged |
| `AVF_INFO/AVIN0001.BNP` | Copy of `AVIN0001.INP` (it is the camera's backup file) |
| `AVF_INFO/PRV00001.BIN` | a7 II card, from Canister, unchanged |
| `AVF_INFO/AVIN0001.INT` | Made for this package: 2,457,600 zero bytes (200 empty thumbnail slots) |
| `PRIVATE/AVCHD/BDMV/INDEX.BDM` | a7 III card, from sony_import, unchanged, lists no videos |
| `PRIVATE/AVCHD/BDMV/MOVIEOBJ.BDM` | a7 III card, from sony_import, unchanged |
| `PRIVATE/M4ROOT/STATUS.BIN` | a7 III card, from sony_import, unchanged |
| `PRIVATE/M4ROOT/MEDIAPRO.XML` | a7 III card, from sony_import, **modified**: its one clip entry was removed and the file padded to its original size |
| `PRIVATE/SONY/SONYCARD.IND` | Empty marker file |

## Checksums

SHA-256 of `a7ii-card-files.zip`:

`821504343cc63a944e4d853a98762efe7c6f9d6dd2eb3daf3c1d9a8c27925950`

`SHA256SUMS` lists every file in `card/` except the `.gitkeep` placeholders. To check them, run this from the top folder of the repository:

```
sha256sum -c SHA256SUMS
```

## Why the video files matter

A first attempt with only the `AVF_INFO` files still gave the error. Adding the `PRIVATE` folders fixed it. This fits the a5000-cfw notes, where a damaged AVCHD index triggered the "Recover?" prompt in an emulator, while a damaged photo index did not.

## Credits

- [Canister](https://github.com/seoeungyul/Canister) by seoeungyul (GPL-3.0): a7 II database samples, at commit `81e548c`
- [sony_import](https://github.com/Epipong/sony_import) by Epipong (GPL-3.0): empty a7 III video files, at commit `181c7be`
- [a5000-cfw](https://github.com/Oein/a5000-cfw) by Oein: notes on the file formats and error prompts (no files used)

Assembled with help from Claude.

## Licence

GPL-3.0, the same as the source projects. See `LICENSE`.

Not affiliated with or endorsed by Sony.
