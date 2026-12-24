# Installing Kuon no Kizuna: Sairinshou, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Kuon no Kizuna - Sairinshou (Japan)** (SLPS-25136), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Kuon no Kizuna - Sairinshou (Japan).iso` | 2,629,107,712 bytes | `a18b0ce60569ab8dc7a0faf98847e9c481e01b3d` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation 2 emulator such as PCSX2, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `KuonNoKizunaSairinshou-EN-v1.0.xdelta` | The patch |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Kuon no Kizuna - Sairinshou (Japan).iso`
2. XDelta patch = `KuonNoKizunaSairinshou-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Kuon no Kizuna - Sairinshou (English).iso`.

### With the command line

```
xdelta3 -d -s "Kuon no Kizuna - Sairinshou (Japan).iso" "KuonNoKizunaSairinshou-EN-v1.0.xdelta" "Kuon no Kizuna - Sairinshou (English).iso"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Kuon no Kizuna - Sairinshou (English).iso` | 2,635,757,568 bytes | `f5e0d7f9fc3a8980894aa2c61900912117203153` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.
- Memory card saves made with the Japanese game load in the English game. The names entered there stay in Japanese.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
