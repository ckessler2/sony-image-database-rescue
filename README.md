# Sony blank image database (a7 II)

Ready-made SD card files for a Sony camera that shows an image database prompt you can't confirm, for example because the centre/OK button is broken:

- "Image Database File not found. Create?"
- "Image Database File error. Recover?"

Copy these files to the card on a computer, and the camera should find a database already in place.

**If your buttons work, you don't need this.** Let the camera create the database, or use MENU > Setup > Recover Image DB.

## Status

| Camera | Result |
|---|---|
| a7 II (ILCE-7M2) | Worked on one camera, December 2026 |
| Anything else | Untested |

If you try it on another model, please open an issue with the model, firmware version, card size and result.

## How to use it

**This erases the card. Copy your photos off first.**

1. Format the card on a computer with the SD Association's SD Memory Card Formatter (Quick format).
2. Unzip `a7ii-card-files.zip`.
3. Copy `AVF_INFO`, `DCIM` and `PRIVATE` to the top level of the card, including the empty folders inside `PRIVATE`.
4. Check that `AVF_INFO/AVIN0001.INP` and `AVF_INFO/AVIN0001.BNP` are both 33,554,432 bytes.
5. Eject the card properly, then put it in the camera.
6. Take a few test photos, and check on the computer that they saved.
7. Copy the whole card to your computer as a master copy.

If the prompt still appears, delete `PRIVATE/M4ROOT` from the card and try again. That is a guess, not a tested fix.

Upload the zip as it is. Git does not store empty folders, so unpacking it into a repository would lose some of them.

## Known limits

- **"?" pictures in playback.** The photo database still lists a few photos from the card it came from. The photos themselves are not included.
- **Video is untested.** The video lists are empty and come from an a7 III.
- **Card sizes are untested.** Some Sony cards have database files of a different size.
- Use it at your own risk, and never on a card holding your only copy of anything.

## What's in the zip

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

SHA-256 of `a7ii-card-files.zip`:

`821504343cc63a944e4d853a98762efe7c6f9d6dd2eb3daf3c1d9a8c27925950`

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
