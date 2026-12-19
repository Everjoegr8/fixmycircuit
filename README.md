<a href="https://github.com/Everjoegr8/fixmycircuit/releases/latest">
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/banner-mobile.svg">
  <img src=".github/readme/banner.svg" alt="FixMyCircuit. Find the fault. Fix with confidence." width="100%">
</picture>
</a>

**FixMyCircuit is a repair bench on your PC.** Open a schematic and a boardview side by side, click a part to light up everything it connects to, and keep your shop's own readings and fixes in one place. Built for iPhone, Samsung, Tecno, Infinix, Itel and Xiaomi repairs, and it works with any brand.

### [Download the installer or portable app for Windows](https://github.com/Everjoegr8/fixmycircuit/releases/latest)

Try everything free for 7 days. A demo workshop opens on first start, so you can click around before adding your own files.

<img src=".github/readme/board.png" alt="A laptop mainboard open in FixMyCircuit with the USB connector selected. Its 8 pins and their nets are listed beside the board." width="100%">

<sub>The open-hardware Olimex TERES-I mainboard, opened from its own layout file.</sub>

## What you can do with it

**Follow a fault**
- Click any pin and the whole net lights up, on both sides of the board.
- Pick two points and the path tracer finds the route between them through coils, fuses and resistors. It only uses connections in the file and never guesses.
- See real copper, not just straight lines, from KiCad, ODB++ and Gerber files.
- Jump from a part on the board to its page in the schematic, and back.

**Keep what your shop learns**
- Save diode, voltage and resistance readings against each model.
- Write down the fix that worked, and find it again in seconds with Ctrl+K.
- Mark up microscope photos with pins, readings and jumper wires.

**Have the bench tools ready**
- USB microscope view, SMD and voltage calculators, IC cross-reference and 15 step-by-step fault guides.
- Mirror and back up an Android phone with a broken screen before you start.
- An optional AI assistant that looks up the real nets, parts and your own readings before it answers. Use your own key, or run it offline with Ollama.

<img src=".github/readme/home.jpg" alt="The FixMyCircuit home screen with the model library, quick actions and workshop totals for the demo workshop" width="100%">

Your library and readings stay on your PC, and no account is needed. The app only goes online for extras you choose: the online board library, tool downloads, or an AI provider.

## Files it opens

Schematic PDFs, and boardviews in `.brd`, BRD2, `.bdv`, `.asc`, `.bv`, `.bvr`, `.cst`, `.fz`, `.cae`, XZZ `.pcb`, GenCAD `.cad` and `.gcd`, Altium ASCII `.pcbdoc`, KiCad `.kicad_pcb` and ODB++ jobs. Gerber copper layers can be added to any boardview.

Encrypted `.fz`, `.cae` and XZZ `.pcb` files need a decryption key, which FixMyCircuit does not ship. Paste the key you already use in Settings.

Read the [full feature guide](docs/FEATURES.md) and [what's new in each version](CHANGELOG.md).

## Install and licence

1. Download from [Releases](https://github.com/Everjoegr8/fixmycircuit/releases/latest). **Setup** installs the app. The other `.exe` is portable and runs from a USB stick.
2. The app is not code-signed yet, so Windows may show a SmartScreen warning. Choose **More info**, then **Run anyway**.
3. After the 7-day trial, press **Request key on WhatsApp** in the app. Keys are checked offline and belong to one PC.

## Build it yourself

You need Node.js 20 or 22.

```bash
npm install          # also rebuilds better-sqlite3 for Electron
npm run dev          # start the app with hot reload
npm test             # parser tests
npm run typecheck
npm run build && npm run test:e2e   # full app test (Linux: xvfb-run -a npm run test:e2e)
npm run dist:win     # build the Windows installer into release/
```

`npm run sample` makes the synthetic board, schematic and photo in `samples/` again.

```
src/main/       Electron main process, SQLite schema and IPC
src/preload/    Safe bridge exposed to the UI as window.fmc
src/parsers/    Boardview readers and the board model
src/renderer/   React, TypeScript and Tailwind UI
src/shared/     Types shared by main and renderer
test/           Parser tests, synthetic fixtures and the Electron end-to-end test
```

Data lives in `%APPDATA%\FixMyCircuit\data`: `fixmycircuit.db` and a `library/` folder of imported files. Set `FMC_DATA_DIR` to use another folder, such as a shared drive.

## Files and copyright

FixMyCircuit opens files that you load yourself. This repository contains only synthetic samples, so please do not commit phone makers' schematics or boardviews to it.

Boardview readers are ported from [OpenBoardView](https://github.com/OpenBoardView/OpenBoardView) (MIT). PDFs are drawn by [pdf.js](https://github.com/mozilla/pdf.js) (Apache 2.0). See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

---

Source code is MIT licensed. Built by [Everjoe](https://github.com/Everjoegr8) at [ERA Technologiz](https://eratechnologiz.com.ng), Lagos, Nigeria.
