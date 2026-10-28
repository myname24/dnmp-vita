# Duke Nukem: Manhattan Project — PS Vita (0.9 beta)

**Status: public beta.** Download the VPK from the [latest release](https://github.com/myname24/dnmp-vita/releases/latest).

A loader that runs the original iOS (ARMv7) version of Duke Nukem: Manhattan Project natively on the PS Vita. This
repository contains the instructions and the game-image preparation scripts. **No original game data is included.**

Most of the game runs at 25–30+ fps; big fights and rain levels can drop to about 18–22 fps. The full game has not
been played through end to end yet, so please report problems (see below).

## Requirements

- A homebrew-enabled PS Vita (HENkaku/Ensō; tested on firmware 3.65) and VitaShell.
- [kubridge](https://github.com/bythos14/kubridge/releases) v0.3.1 or newer under `*KERNEL` in `ur0:tai/config.txt`.
- `libshacccg.suprx` extracted/installed on your own console (needed by vitaGL).
- Your own iOS game, **version 1.0.11**, with a decrypted ARMv7 executable. The PC/Steam files are not compatible.
- A PC with Python 3 (once, to prepare the game image).

## Installation

1. **Prepare the game image** with [the preparation tools](https://github.com/myname24/dnmp-vita/tree/main/tools/data-prep)
   (Python 3, no extra packages). Extract your IPA as a ZIP, then:

   Windows PowerShell:
   ```powershell
   py -3 prepare_image.py "C:\path\to\Payload\DukeNukemMP.app\DukeNukemMP" --output-dir output
   ```
   Linux/macOS/WSL:
   ```bash
   python3 prepare_image.py "/path/to/Payload/DukeNukemMP.app/DukeNukemMP" --output-dir output
   ```
   The script accepts only the exact supported executable and writes `output/dnmp_ios.img`. It does not decrypt anything.

2. **Copy to the Vita**: the **contents** of `Payload/DukeNukemMP.app/` plus `output/dnmp_ios.img` into
   `ux0:data/dnmp_ios/`, keeping the original folders (no nested `DukeNukemMP.app/`):
   ```text
   ux0:data/dnmp_ios/
   ├── dnmp_ios.img
   ├── DukeNukemMP
   ├── duke/
   ├── data/
   ├── sys/
   └── other original app files
   ```
3. **Install the VPK** with VitaShell and start **Duke Nukem: Manhattan Project**.

Upgrading from an alpha: install the new VPK only. Keep `Documents/` (your saves), your configuration and the existing
`dnmp_ios.img` (unchanged since the alpha).

## Controls

| Input | Action |
| --- | --- |
| D-pad / left stick | Move |
| Cross | Jump |
| R | Attack |
| Circle | Kick |
| L | Pipe bomb |
| Square / Triangle | Previous / next weapon |
| Select | Zoom |
| Start | Pause / back |
| Front touchscreen | Menu selection and touch controls |

## What's new in 0.9 beta

- Faster: more of the game's hot code translated to native ARM, NEON maths, multi-core vertex work.
- Automatic quality scaling: when the frame rate drops, rain density, shadows, effects and then draw distance are
  lowered one step at a time and restored when it recovers (`adaptive.txt`, `noadapt.txt`).
- Far fewer sound hitches: short sounds are decoded once and kept in RAM, and the sounds you have heard are remembered
  (`sndwarm.txt`) and prepared in the background at the next start.
- Smoother autosaves (no save-thumbnail writes).
- Fixed: characters and enemies drawn black or too dark.
- Quiet logging by default: one small `log.txt`, nothing piling up on the memory card.

## Known issues

- Big fights and rain levels can drop to about 18–22 fps.
- Short freezes (up to ~0.5 s) when music or ambience starts, and the first time a sound effect is ever played.
- Level loads take several seconds.
- Not yet played through end to end; an episode 1 → 2 transition warning was seen in the log while play continued.

## Options

Empty (or one-line) files in `ux0:data/dnmp_ios/`:

| File | Effect |
| --- | --- |
| `adaptive.txt` | `<target fps> <highest level 0-6>`, default `25 6`; `25 0` keeps full quality |
| `noadapt.txt` | no automatic quality changes |
| `rain.txt` | rain density in percent (1–99) |
| `nosndwarm.txt` | do not remember / prepare sound effects |
| `diagnostics.txt` | detailed per-launch reports for bug reports |

## Reporting a problem

Open an issue at https://github.com/myname24/dnmp-vita/issues with:
- `ux0:data/dnmp_ios/log.txt` (this launch) or `log_prev.txt` (the launch before a crash);
- Vita model/firmware, plugins, episode/level and steps to reproduce; crash, visuals, sound, low fps or stutter.

For a detailed report, create an empty `diagnostics.txt`, reproduce the problem, exit, and ZIP the folder named in
`ux0:data/dnmp_ios/latest_report.txt` (under `reports/`). Delete `diagnostics.txt` afterwards: it writes much more to
the card. `fullprofile.txt` adds a CPU profile on top (for developers; it slows the game down).

Never attach game files, `dnmp_ios.img`, saves or personal information.

## Credits

Runtime projects: [kubridge](https://github.com/bythos14/kubridge), [vitaGL](https://github.com/Rinnegatamante/vitaGL),
libogg/libvorbis (Xiph.Org), VitaSDK. Duke Nukem: Manhattan Project is a trademark of its owners; this project is not
affiliated with or endorsed by them.

## Package verification

VPK SHA256: 9e94cdef03cb138aa4ea4346f4545c5024175e83b3aba867fcd8ecf041d426ce
VPK size: 890064 bytes.
