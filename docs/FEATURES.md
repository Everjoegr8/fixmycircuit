# FixMyCircuit feature guide

The core features in detail. Newer additions are in the [changelog](../CHANGELOG.md).

- **Brand → Model → Category library.** The sidebar groups everything per
  phone model under Fault Solutions, Diode Readings, Schematics/PDF, BoardView
  and Board Photos. Files you import are copied into the app's data folder so
  they open offline. Ctrl+K searches models, files, fault fixes and readings.
- **Schematic viewer (pdf.js).** Fast text search for part and net names
  (Ctrl+F, Enter for next match), zoom, drag to pan, page jump. "Find on board"
  sends the selected text to the boardview.
- **Boardview viewer.** Reads `.brd` (Test_Link, plain and encoded), BRD2,
  `.bdv`, `.asc`, `.bv`/`.bvr` (BVR1 and BVR3), `.cst`, `.fz`, `.cae`, XZZ
  `.pcb`, GenCAD `.cad`/`.gcd`, Altium ASCII `.pcbdoc`, "Panel" `.cad`
  exports, KiCad `.kicad_pcb` and ODB++ jobs (all ported from or modelled on
  OpenBoardView's readers). Cadence Allegro binaries get a clear message.
  - **Real board view:** the board is filled inside its real outline in a
    solder-mask colour, parts are drawn at their real angle with real-looking
    bodies (MLCCs, resistors, ICs, BGAs, connectors, shields) and gold pads with
    their real size and direction. When the file stores pad sizes and part
    outlines (KiCad, ODB++, GenCAD, Altium) they are used exactly; when it only
    stores pin centres (most phone boardviews) the shapes are worked out from
    the pins (OpenBoardView's method, extended to classify chip, SOT, QFN/QFP,
    SOIC/connector rows, BGA and irregular parts). A Classic (wireframe) look,
    five board colours, x-ray of the other side (X) and pin numbers/net names
    written on pads when zoomed in are in the view menu.
  - **Net tracing:** click a pin or search a net and the rest of the board dims
    while every pad, every part and the ratsnest of that net light up; pins on
    the other side show as rings through the board. Step through the net's
    pins with N / Shift+N (it flips sides for you), and "Whole rail" also lights
    every net the rail feeds through coils, fuses, ferrites and 0 Ω links.
  - Click a part to list its pins and nets, search parts and nets, flip
    top/bottom (Space), rotate (R), fit (F). "Schematic" jumps to the part or
    net in the PDF. The app only shows boards from files you open; it does not
    include any phone maker's boardviews.
- **Repair panel (split pane).** Next to any open schematic, boardview or
  photo, shows the model's readings and fault solutions, filtered to the part
  or net you selected. Add a reading or a fix right there.
- **Shop Contributor Mode.** Add a microscope photo of the motherboard, drop
  colour-coded pins (diode, voltage, resistance, note) on components, type the
  reading (for example `0.452`), and draw jumper wires with labels. Everything
  is saved to SQLite with the technician's name.
- **Fault solutions and diode readings** stored in SQLite (`better-sqlite3`),
  editable in the app.
- **Offline storage tools.** Open the data folder, back up the database, or
  export all guides, readings and jumpers as JSON (Settings).

Encrypted `.fz`, `.cae` and XZZ `.pcb` boardviews need a decryption key, which
FixMyCircuit (like OpenBoardView) does not ship. Paste the key you already use
in Settings.
