# Gamebuino Classic (GBUC) — NextUI pak

<!-- OWNED BY THIS REPOSITORY. plan.md §12 OD-22: ./publish.sh validates this file (gate 6), it
     does not regenerate it. Re-pull the core INSTALL text on purpose with ./publish.sh --seed-readme. -->

`GBUC.pak` runs Gamebuino Classic game images (`.hex`, ATmega328P + Nokia 5110 /
PCD8544 84x48) on NextUI **tg5040** (Trimui Smart Pro / Trimui Brick) through
`gbuc_libretro.so`, a C11 libretro core (libc + libm only, no SDL, no threads).

**Download `GBUC.pakz` from the [latest release](https://github.com/wil-low/nextui-gbuc-pak/releases/latest)** and unzip it at the
**root** of the SD card. `GBUC.pakz.sha256` is the checksum of that archive.

The core, its spec and its evidence live in the source repository [https://github.com/wil-low/gamebuino-classic-libretro](https://github.com/wil-low/gamebuino-classic-libretro). This repository is
the publishing surface: `pak.json` (what the Pak Store reads), the pak payload sources in `pak/`,
and the licence set. Citations in the text below (`plan.md §N`, `§12 OD-N`, `doc/…`, `handoff §N`)
point into that source repository.

| | |
|---|---|
| System / tag | [Gamebuino Classic](http://legacy.gamebuino.com/Main_Page.html) / `GBUC` |
| Platform | tg5040 |
| Content | `Roms/Gamebuino Classic (GBUC)/` — `.hex`, 8+3 (DOS) names |
| Ships | `GBUC.pakz` (release asset), `Emus/tg5040/GBUC.pak/`, three samples |
| Debug log | `.userdata/tg5040/logs/GBUC.txt` |
| Licence | MIT, Copyright (c) 2026 Andrii Ivushkin, derived from Simbuino (MIT) — see `NOTICE`, `THIRD-PARTY.md` |

### Install (NextUI tg5040 — Trimui Smart Pro / Trimui Brick)

1. Copy `GBUC.pakz` to the **root** of the SD card (not into a folder).
2. Reboot the device. NextUI's boot script unzips every `*.pakz` on the SD root,
   writes its log to `.userdata/tg5040/logs/GBUC.txt`, and deletes the archive.
3. Games appear under `Games → tg5040 → Gamebuino Classic (GBUC)`.
   The pak ships **three samples**: `BRAVERAT.HEX`, `MOUMOU.HEX` and `TOP_CAP.HEX` (a port of Top Cap —
   Thunder Gryph Games, 2024), copied byte-for-byte under
   **8+3 (DOS) names**, which is the device's filename limit (plan.md §12 **OD-19/OD-29**). Add your own `.hex`
   files to `Roms/Gamebuino Classic (GBUC)/` on the SD card, and keep those names 8+3 too — the legacy
   catalogue of downloadable Gamebuino Classic games is
   http://legacy.gamebuino.com/classic_games/index.html, and a `.hex` from there is exactly what this core
   runs (the games belong to their authors, plan.md §4).
   Saves live in `Saves/GBUC/<rom>.SAV`, one file per game, named after the ROM (plan.md §6.6).
4. Exit a game with the **Menu** button (NextUI handles the exit; the core adds
   nothing, plan.md §3 turn #18).

**Manual install (faster iteration):** copy `Emus/tg5040/GBUC.pak/` and
`Roms/Gamebuino Classic (GBUC)/` straight onto the SD card root and restart
NextUI — no reboot round-trip.

**Uninstall:** delete

```
/mnt/SDCARD/Emus/tg5040/GBUC.pak
/mnt/SDCARD/Roms/Gamebuino Classic (GBUC)
/mnt/SDCARD/.userdata/tg5040/GBUC-gbuc
/mnt/SDCARD/.userdata/tg5040/GBUC
```

### v1 caveats (verbatim, plan.md §1/§7)

- **SD card emulation: read-only model shipped** (plan2-port P4b, plan.md §12 **OD-25**). The core
  answers SD commands from a shared image `$SAVES_PATH/GBUC/SDCARD.IMG` (built by `tools/mksdimg.sh`
  in the source repo): one SPI bus, two subscribers — the panel gates on CE/PC1, the card on CS/PB2.
  It is the menu switch **"SD Card (Read-Only)"** (`gbuc_sd_enabled`) — the one axis the measurements
  have not settled, so it ships as a switch and not a code default; measured on all three shipped
  titles (240 frames each, A pressed): `sd cs=322 active=no`, zero card commands. **Writes are not
  modelled** (P4c deferred) and the LOADER's `.SAV` EEPROM-dump path stays closed (OD-11: no
  bootloader) — the core never writes the image. Game saves are covered by the per-ROM `.SAV` file
  and by savestates. Design and the reopen triggers: `doc/sdcard.md`.
- No battery/ADC telemetry, no I2C/TWI, no USART, no backlight control
  (brightness is NextUI's).
- tg5040 only: no tg5050 / h700 builds.
- No `.media` box art, no overlays, no shader presets, no Pak Store submission.
- Savestates are refused across games (the state header carries the ROM CRC/size).
- **No Start and no Select** — the Gamebuino has 7 switches: 4-way + A + B + C.
  A→A, B→B, C→X (`default.cfg` binds them explicitly). The pak's Control page declares
  **L1, R1, L3, R3 as `NONE`** (no function: the console has no such switch) and keeps
  L2/R2 bound-but-unused (plan.md §6.9).

### Names and brands (whose name is whose)

- **Gamebuino** is the trade name of **Papillon Ingénierie SAS** (Saint-Étienne, France) — the company
  that designs and sells the Gamebuino consoles, "exercant son activité sous le nom commercial
  « GAMEBUINO »" per its legal notice (https://shop.gamebuino.com/en/content/2-legal-notice; the French
  text governs). This pak is an **independent emulator**: **not affiliated with, endorsed by, sponsored
  by, or approved by** Gamebuino / Papillon Ingénierie SAS, and no endorsement is suggested. The name is
  used nominatively, only to say which console the core emulates (the tag `GBUC`, the folder
  `Roms/Gamebuino Classic (GBUC)/`, the words "Gamebuino Classic").
- "Gamebuino Classic" here names the **2014 board**: ATmega328P @ 16 MHz, 84x48 Nokia 5110 / PCD8544
  panel (plan.md §2), the machine documented at the legacy wiki http://legacy.gamebuino.com/Main_Page.html
  (the same site whose Memory page defines the `.SAV` convention this core follows, plan.md §6.6). It is
  **not** the 128x64 ST7565 machine that carries the same name today.
- **NextUI**, **tg5040**, **Trimui Smart Pro** and **Trimui Brick** are the device ecosystem's names,
  trademarks of their respective owners; GBUC is a community pak for tg5040, not an official NextUI part.
- **libretro** is the API of the libretro / RetroArch team; `src/libretro.h` is their MIT header copied
  verbatim with its notice intact (`THIRD-PARTY.md` §2).
- **Simbuino** is Mark Feldman's (Myndale) emulator — MIT, and the engine this core translates
  (`THIRD-PARTY.md` §1, `LICENSE.TXT`).
- The **Gamebuino library** the games are compiled against is **LGPL-3.0, © Aurélien Rodot** (its tree
  ships `lgpl-3.0.txt`). GBUC links **no** library code (libc + libm only, the §8 audit) and a `.hex` is
  a program *compiled from* that library, not a link of it (`THIRD-PARTY.md` §4/§5).
- The sample games in this pak — **`BRAVERAT.HEX` and `MOUMOU.HEX` — are the core author's own games**
  (Andrii Ivushkin, plan.md §12 **OD-19**); the third, **`TOP_CAP.HEX`**, is the author's own port of
  Top Cap (Thunder Gryph Games, 2024, plan.md §12 **OD-29**). The OD-19 pair were published by their author on **GitHub only** — never
  on gamebuino.com — so the site's shared-creation terms (legal notice Art. 9) attach to nothing here, and
  shipping them in this pak is the author's own permission. The other corpus titles (`blocks.hex`,
  `a2k.hex`, `sndfx.ino.hex`) belong to their respective authors, are gate titles (plan.md §10.4) and are
  **not shipped**.

## AI-assisted development

**This project was developed primarily with AI coding agents, under human direction and review.**
In plain terms: the source code was written by agents, not typed by hand by the author — and the author
is the one who decided what it does, and is responsible for it.

- **The author's part** is everything that determines the software: the target behaviour and the hardware
  facts, the architecture and module boundaries, every technical decision (each one is written down with a
  number in `doc/plan.md` §12), the toolchain, the gates, the **testing on the real device** (tg5040 runs,
  log captures), the reproduction and diagnosis of failures, and the acceptance of every change.
- **The agents' part** is the production of code and prose: implementation, refactoring, debugging drafts,
  documentation drafts.
- **No agent output was treated as authoritative.** A change lands only after it is measured: the gate
  (`tests/run-tests.sh` — 23 stages, frame hashes, per-title exit codes, warning-free build) and, for
  device behaviour, a run on real hardware. The measurement rules the project follows are in `doc/`.
- The author is the maintainer and the liable party for this code, its licence notices and its bugs.
  Issues and pull requests are handled under the same rule; contributors stay responsible for what they
  submit, AI-assisted or not.

We do not enumerate the models, tools or prompt counts: the disclosure that matters is who is responsible
and how the result was verified.
