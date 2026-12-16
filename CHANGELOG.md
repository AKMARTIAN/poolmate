# Changelog

Version history of PoolMate. Archived snapshots live in `versions/`. Up to and including
**v28** this was a standalone planner served from `index.html` here. **v29** merged it with
the epMotion Protocol Builder and was a lab download only. From **v30** the merged program is
public again, at the same address. From **v31** it also works without a robot.

## v32 — A logo, and a proper front page

- **PoolMate has a logo:** three drops flowing into one tube. It is in the app header, the
  browser tab and the home-screen icon. The files are in `assets/`.
- **The GitHub page** now opens with the logo, badges, a light and dark showcase picture,
  and a quick start for both ways of working. Screenshots of every part are in
  `screenshots/`.
- The **Who pipettes?** cards are left-aligned like every other card.
- In by-hand mode, the phone checklist points to **Print / save PDF** on the Bench sheet
  tab, not to the deck setup sheet that by-hand mode does not have.

## v31 — No robot? PoolMate works by hand

Pool, Normalize and Dilute now ask **Who pipettes?** Choose **Me, by hand** and PoolMate is a
calculator with a bench sheet: no instrument, no deck, no protocol, nothing to set up first.

- **The same arithmetic as the robot.** A by-hand job is solved by the robot's own solver, on a
  copy with every vessel a 1.5 mL tube. Only two things change: the smallest volume is yours
  (1 µL unless you set it), and there is no tip-range check. With the same inputs and the same
  smallest volume, both give the same volumes. `test/hand.mjs` checks this.
- **Steps, not tables.** Each tube is named by what goes in it: `HOT-D1` and `HOT-D2` for a
  serial dilution, `LIB4-N` for a normalized library, `S3-DIL` for a diluted sample, `POOL`
  and `LOAD` for the pool and the loading dilution. Positions are never mentioned. Buffer goes
  in first, the sample after, and every step says when to mix.
- **Bench sheet tab** (in place of Review & export): **Print / save PDF** gives a sheet with
  tick boxes, a numbered step list and operator/date/checked-by lines. **Download .txt**
  gives a plain text copy for a lab notebook. **Open the checklist** works on a phone and can
  be saved as a page of its own. If the Load tab has a sequencer set up, its steps follow on.
- **Fix:** the buffer total under a pool or dilution job counted only the first step of a
  serial dilution. It now counts every step. The protocol was never short: what the operator
  loads has always been worked out from the commands. Only the figure on screen and in the
  plan file was low.

## v30 — PoolMate is public again, and sets itself up for your instrument

v29 could not go on a public page: it carried the labware library (Eppendorf's) and the lab's
own instrument setup, and anyone else would have got a tool assuming a deck they do not have.
v30 takes both out of the public copy instead of hiding it.

- **Set up your instrument.** Load one `.export52` your epMotion exported, any protocol will
  do. PoolMate reads the model, the worktable ID, the labware library, the deck the method
  used and the ThermoMixer position from it. You confirm what one file cannot show, the
  tempered positions, and name it. It stays in your browser; nothing is uploaded.
- **Instrument files.** Export a set-up instrument as a `.poolmate-instrument.json` and anyone
  in your lab loads it with the same button, so a lab's machines are set up once.
- **Example instruments.** PoolMate opens on an example 5073t and an example 5075t. Everything
  works on them except the `.export52`, which needs your instrument's worktable ID and labware
  library and stays locked until you set one up.
- **A project from someone else's instrument** opens on the same model here, and says so,
  instead of being refused.
- **The 5075 is called the 5075t**, which is the model it is.
- **The address serves the app.** The landing page is gone. What it said that the program did
  not (what has not run on an instrument yet, where v28 is, whose trademarks these are) is
  now at the foot of the app.

**v28** stays at [`versions/PoolMate_v28.html`](versions/PoolMate_v28.html) and still runs.

Not affiliated with or endorsed by Eppendorf. Check every protocol in epBlue's simulation
before running it.

## v29 — one program: PoolMate and the epMotion Protocol Builder, merged

PoolMate and the Protocol Builder did much of the same arithmetic in two codebases. In one
week the same defect was found and fixed in both, separately, four times — serial dilution
building intermediates at the working volume, a unit lookup defaulting instead of failing,
tip capacity ignored at the top end, and a position picker built from scratch in each. They
are now one program, and it keeps the name the lab says.

- **It writes the protocol.** Everything v28 did, plus the `.export52` that epBlue imports
  and the printable deck setup sheet. The robot runs the plan instead of you transcribing it.
- **Positions are picked on a picture.** The rack and the plate are drawn beside the
  question, built from the solved run; you tap a tube or a well. Gone: a dropdown of 24 tube
  numbers, two free-text well boxes, and having to invent an empty reagent on another tab
  before you could name a destination.
- **Take to the lab covers the whole job**, not just the part after the robot: the deck, the
  tubes and troughs, the libraries, the run, then the denaturation and the flow cell.
- **The Load tab reads the pools the run makes** rather than concentrations typed a second
  time, and an unreachable target can set the run's endpoint.
- **The worklists are still here** — `DNA.csv`, `Buffer.csv`, the pre-dilution file, the
  loading dilution, the normalisation pair — written from the same solve as the protocol, so
  the two cannot disagree about a volume. The rack numbers are worked out from the deck and
  printed, instead of being asked for.
- **Quick pool** is the Pool tab's Target choice: fmol per sample, total fmol, nM and volume,
  or equal volume. Its table downloads as a CSV.

**Where it is.** v29 is a single HTML file in the lab's private toolkit repository, because
it carries the instrument's labware library. Ask whoever runs the instruments. This page
links to it.

**v28** is archived at [`versions/PoolMate_v28.html`](versions/PoolMate_v28.html) and runs
exactly as it did. It is no longer being fixed.

## v28 — Take to the lab gives you a PDF sheet and a checklist page of its own
- **Set up first.** Every bench checklist now opens with a *Set up — have these ready
  before you start* block: each library with its position and the volume that will be taken
  from it, the total buffer or diluent the plan uses, the empty tubes or wells it needs and
  what each will hold. They tick off like any other step.
- **PDF sheet.** A fixed copy of the whole plan — the set-up list, every step in order with
  a box to tick, and *What this leaves you* (where, what, and whether that is the end) —
  with lines for operator, date and checker. It is written by the page itself, with no
  library and no print dialog, so the same plan always gives the same sheet.
- **Checklist page.** The checklist as an HTML file of its own. It opens on a phone or the
  bench PC with no PoolMate behind it, shows the step you are on at the top, records the
  time each step was ticked, keeps its place if the page is closed, and prints.
- Both are on the checklist panel, for every plan that has one: pooling from the endpoint,
  fixed-script worklists, Quick pool and the Dilute tab.
- **Fixes found on the way.** Quick pool gave a library needing less than half the rounding
  step a transfer of 0 µL and said nothing; it now says that library would not be in the pool.
  The Dilute checklist called every vessel of a serial dilution by the one well label ("add
  S1 from A1 into A1"); each step's tube is now named.

## v27 — worklists a robot can run, a consistent Load tab, and a calmer page
- **One Pool tab.** *Plan backwards* is no longer a tab of its own: Pool now asks how you
  want to plan it — **from the endpoint** (what was Plan backwards: the bench guide, the
  pool plan for the Protocol Builder, or worklists) or **for a fixed pooling script**
  (DNA.csv + Buffer.csv, plate normalising, Quick pool). Samples typed under one are carried
  to the other when its table is empty, shares included, and the choice is remembered.
- **Worklist rows no tip can carry are split.** A buffer top-up or a dilution above 300 µL
  was written with the tool `OVER_CAPACITY`, which is not a tool, and (for the pool buffer,
  the Dilute and the Normalize exports) with no warning. Such a row is now split into equal
  strokes that add up to the same volume. Rows of 0 µL — a library with a share of 0, a pool
  that needs no buffer — are left out instead of being written as a transfer of nothing.
- **A pool is never built on top of a library.** With the defaults, Tube layout wrote the
  pool into rack 1 well A1, the first sample's own well. Choosing Tube now moves the
  destination to rack 2, and a worklist whose pool well still holds one of its libraries is
  refused by name.
- **Pre-dilution wells skip wells that are in use.** With nine or more samples the default
  dilution start (A2) is a sample well; the plan now takes the next free well and refuses to
  run off the end of the plate.
- **Share 0.** A library left out of the pool no longer raises "below the minimum transfer",
  no longer makes auto-bump divide by zero, and a pool with share 0 in the Load tab is left
  out rather than counted as 1.
- **Load, Illumina.** The volumes to take from each pool and the dilution steps disagreed
  whenever a serial dilution was needed ("combine 0.6 µL", then "dilute 27.6 µL of it").
  The pools are now scaled together until the combined pool covers what the dilution draws,
  and the intermediate is made in 100 µL rather than in the full loading volume, so a
  NextSeq load no longer asks for 1.3 mL of HT1 twice.
- **Quick pool.** The nM mode now reports the buffer to add and refuses a target the samples
  cannot reach, instead of printing volumes that exceed the final volume. The results table
  header showed a raw `${…}` template; fixed.
- **Smaller fixes.** A negative or zero concentration read is refused instead of averaged in;
  two samples in one source well are flagged; auto-bump warns when it grows the pool past
  the vessel; a single-step dilution that needs less diluent than the minimum transfer says
  so; the inputs CSV keeps the Share column through export and import; *New / clear all*
  clears the Load and Plan backwards tabs too.
- **Page.** Samples come first on the Pool tab, then the target; run details and Quick pool
  are below. File buttons moved to a toolbar at the top, leaving one slim sticky bar with the
  three actions. Any action scrolls to its result. One accent colour, headings inside their
  cards, form rows that line up, a sample table whose Share column is on screen at laptop
  width, and full-width cards on the other tabs. The guide now covers Plan backwards, and the
  Dilute tab no longer says it writes no robot file.

## v26 — plan backwards writes the instrument files, and the tube volume counts
- **Instrument files out of the Plan backwards tab.** The tab planned a pool from the
  endpoint and then stopped at a bench guide. It now also writes the files that run it:
  a `.poolplan.json` the [epMotion Protocol Builder](https://github.com/AKMARTIAN/epmotion-toolkit)
  turns into a single `.export52` that pools, mixes, dilutes to the loading concentration
  and mixes again — or `DNA.csv` + `Buffer.csv` worklists per stage, with the deck table
  and the exact epBlue import order on the page.
- **What the instrument cannot do, said plainly.** An `.export52` carries literal volumes
  in its commands and there is no list-driven transfer in the verified command set, so no
  protocol file can read a CSV at run time. The two routes are alternatives, not a pair —
  "load the protocol and upload the CSVs" is the natural guess and it would cost a session
  at the bench. A worklist also has no mixing in it and epBlue cannot mix between two
  imported lists, so a two-stage plan by that route is two runs with a mix by hand between
  them. The page says all of this where the buttons are.
- **Volume you have.** The backwards table asked for concentration and fragment size but
  not volume, so nothing checked whether a library could give its share, and the plan file
  declared `transfer + dead` as the tube's contents — a number worked back from the
  program's own answer, written into the `<Worktable>` where epBlue checks every draw
  against it. There is a column for it now. A library that cannot cover its share is
  refused by name, with the loading volume, loading concentration or share that would fit;
  every candidate pool is tested against what the tubes hold; and a blank cell still means
  "not measured", never "empty" — those rows are named in a warning instead.
- **Share of the pool, shown as you type.** The Share column has always taken ratios, so
  4 and 1 mean the same as 80 and 20 — which is fine until you have typed 4 and 1 and want
  to know you asked for 80/20. The sample summary now reports the split live, and the
  column says percentages are allowed.
- **The accuracy aim is weighted by the share.** Rounding a transfer by 0.1 µL moves the
  pool by `(0.05/vol) × that library's share`, so holding a library carrying 5% of the pool
  to the same absolute transfer as one carrying half means growing the whole pool — and
  spending the major library — to buy an accuracy too small to measure. With equal shares
  the two are identical, so an equimolar pool is unchanged.
- **Fixes.** `roundTo` returned `Math.round(v/step)*step`, so 19 × 0.1 came out as
  1.9000000000000001 and travelled into worklist CSVs and bench sheets as a volume a human
  reads; it is snapped to 6 decimals, far finer than any tip. The two-stage warning blamed
  the vessel in every case, which reads as nonsense when the vessel is three times the
  volume quoted; it names the reason it actually was. A refusal could suggest
  "pre-dilute from 30.93 nM to 30.93 nM (about 1 part in 1)"; it now says diluting will not
  fix that one.

## v25 — per-sample share, and a link to the epMotion Protocol Builder
- **Share column in the Pool tab.** Each sample now carries a relative share of the pool:
  1 everywhere is equimolar (what PoolMate has always done), 2 gives that library twice the
  representation, 0 leaves it out. Volumes, the buffer top-up and the achievable-target check
  are all share-weighted; the pooling table shows the intended share next to the share the
  sample actually ends up with after rounding, and the CV is measured against the intended
  share rather than against a flat average. Shares apply to **one-tube pooling only** — a
  normalize layout gives every well the same amount by definition, and now says so.
- **Pool plan export.** Every pooling run also writes `<prefix>_pool.poolplan.json`: the
  samples, the target, the settings and the worked-out volumes in one small file.
- **Pool plan import.** The *Import CSV* button now also accepts a pool plan, so a plan
  written by the Protocol Builder (or an earlier PoolMate run) fills the sample table. A plan
  measured in **pg/µL** is converted to ng/µL on the way in, since that is what PoolMate's
  mass mode works in.
- **What the link is for.** The [epMotion Protocol Builder](https://github.com/AKMARTIAN/epmotion-toolkit)
  imports a plan on its Pool tab and writes a ready-to-run `.export52` — the pre-dilutions,
  the pooling and the mixing in one protocol — so there are no worklist CSVs to load at the
  instrument at all. Both programs use 660 g/mol per base pair and a shared test checks on
  every build that they land on the same volumes. The `DNA.csv` / `Buffer.csv` worklists are
  unchanged and still work with the fixed epMotion pooling methods.

## v24 — more Load presets (native barcoding, Flongle, NextSeq 1000/2000)
- Added flow cell presets that were missing:
  - **ONT native barcoding (NBD114) on MinION/GridION** — 10–20 fmol, notably lower than the
    plain ligation kit.
  - **ONT native barcoding on Flongle** — 5–10 fmol, with the Flongle loading mix
    (15 µL SB + 10 µL LIB/LIS + 5 µL library = 30 µL) and its priming mix noted.
  - **ONT long reads (>10 kb)** — flagged as load-by-mass, so no fmol target applies.
  - **NextSeq 1000/2000 Standard SBS** — 650 pM onboard / 65 pM manual denature.
  - **NextSeq 1000/2000 XLEAP-SBS** — ~75% of the Standard SBS concentration (488 pM), with
    the P1/P2 vs P3/P4 adjustment and a titration recommendation in the note.
- Rapid kits (SQK-RBK114, specified by mass) and NovaSeq 6000 / NovaSeq X are called out in
  the Custom preset notes rather than given invented numbers.
- Selecting a preset with no defined value now **clears** that field instead of leaving a
  stale one, so you cannot accidentally load with a previous instrument's volume.
- Detailed PDF gained a full preset/source table.

## v23 — new Load tab: flow cell loading (ONT + Illumina)
- A fourth task, **Load**, works out what to put on a flow cell. Pick the **platform** and a
  **flow cell / kit preset**, then enter **one pool or several pools to combine** (nM, or
  ng/µL + size bp). A per-pool **Share** sets relative representation — all 1 is equal molar.
- **Oxford Nanopore:** target load in fmol → µL of each pool, the Elution Buffer top-up that
  fills the library slot, and the loading mix (SB + Library Beads/Solution + library) to load
  via the SpotON port.
- **Illumina:** loading concentration in pM and final volume → combined pool molarity, then
  the dilution steps down to the loading pM, split into serial steps when one step would not
  be pipettable. The denature step is deliberately **not** calculated — it is
  instrument-specific and the guide points to the vendor's Denature and Dilute protocol.
- Presets carry sourced vendor starting points and every value stays editable, with a Custom
  option; the results repeat a "confirm against your SOP" note and the preset's source note.
- Live tube graphic of the loaded library, a per-pool breakdown table, bench steps, and a
  downloadable `flowcell_loading.csv`.
- Guide and both PDFs extended to cover the Load tab and the preset defaults.

## v22 — Quick pool works for any pooling style
- Quick pool no longer requires an fmol target. Pick whichever target style matches your SOP:
  - **Equimolar — fmol per sample** (as before)
  - **Equimolar — total fmol split equally** (as before)
  - **Equimolar — target nM in a final volume** (Illumina style; same maths as Generate
    worklists, but as a manual table)
  - **Equal volume from each sample** — plain volumetric pooling
- Only the fields for the chosen style are shown, and only those are required.
- Equal-volume pooling is not equimolar, so the results explain that the CV is expected and
  each sample contributes a different number of molecules. The exported CSV records the
  mode, whether it was equimolar, the volume per sample and the total transfer volume.
- Guide and both PDFs updated with a target-styles table.

## v21 — choose the output well everywhere + full guidance
- **Dilute gained a Plate view** (toggle with Tube view) showing stock plate → diluted plate,
  plus per-row **In well** and **Out well**. The epMotion dilution export now uses those wells
  instead of auto-assigning them.
- **Pool (Plate layout) gained a per-sample "Out well"**, so a sample can be normalized into
  any well of the output plate; `DNA.csv`/`Buffer.csv`, the worksheet, the inputs CSV, the
  blank template and instrument-CSV import all carry it.
- So all three tasks now let you pick exactly where each sample lands, and the live graphic
  and exported worklists agree.
- **Fixed:** the in-app user guide could never be opened (nothing un-hid the panel) — the
  header button now opens it. Dilute inputs are now saved with the run like the other tabs.
  Removed dead code (the old tube-graphic renderer and the retired Plate/Tube toggle).
- **Guidance rewritten:** the in-app guide now has nine sections covering all three tabs
  step by step, and both PDF guides were regenerated with full how-to coverage (the detailed
  one is re-embedded for the in-app download). README refreshed.

## v20 — transfer-aware graphics (source → destination, with volumes)
- Every preview now shows **where each sample goes and how much**:
  - **Pool** follows the Layout choice — **Tube** draws source plate → pool tube (with the
    pooled tube filling in layers, one per sample plus buffer); **Plate** draws source plate →
    output plate. The old manual Plate/Tube toggle is gone; the preview follows the layout.
  - **Normalize** draws library plate → normalized plate with the exact well mapping.
- Each graphic is paired with a **transfer list**: `S1 · A1 → A1 · 3.1 µL + 13.6 µL buffer`,
  and wells carry tooltips with their volume.
- **Normalize gained an optional "Output well"** per library (defaults to the same well), so a
  library can be moved — e.g. **A3 → D5** — and the exported DNA/Buffer worklists follow it.
- Fixed a repaint issue from the fixed-attachment background.

## v19 — fill animations + bolder task tabs
- **Fill animations:** tubes now fill from the bottom up (Dilute previews, dilution-result
  mini tubes, and the Pool single-tube graphic), and Normalize plate wells pop in with a
  staggered delay. The input→output arrow has a flowing dashed line.
- **Task tabs** are now clearly coloured sections — Pool (indigo), Normalize (teal), Dilute
  (amber) — each with a thick top accent, gradient fill when active, and a lift on hover, so
  they read as real tabs instead of blending into the page.
- Respects `prefers-reduced-motion`.

## v18 — live Dilute tubes + visual polish
- **Dilute** now shows a live **virtual tube** per sample as you type — a proper glass tube
  with teal DNA (stock) over light-blue buffer, sized to the real ratio, with volume labels
  and a legend. Incomplete rows show a faint empty tube prompting for target/volume.
- Global polish pass: soft gradient background, gradient primary buttons with hover lift,
  focus rings on inputs, and consistent card shadows.

## v17 — live section graphics + cleaner Pool actions
- **Normalize** now shows a live **two-plate graphic** (library input plate → normalized
  output plate) with each library colour-coded in its well on both plates, an arrow, and a
  legend — so you can see which sample goes where as you type.
- **Dilute** now updates its tube preview and table **live** as you enter values (no need to
  click Calculate first).
- Removed the redundant top "Choose your workflow" cards (they just re-triggered the bottom
  buttons). The Pool tab now has a short lead line explaining its three distinct actions —
  Calculate molarities, Quick pool table, Generate worklists — which live once in the action bar.

## v16 — Normalize inputs saved with the run
- Normalize inputs (unit, target, volume, and the library rows) are now part of
  **Save run / Open run** and the unsaved-session recovery banner. As with the rest of
  the app, a plain page reload still starts blank — Normalize only comes back when a run
  is saved/restored. **New / clear** now resets the Normalize tab too.

## v15 — tabbed redesign + dedicated Normalize task
- Reorganized the app into three clear tabs — **Pool**, **Normalize**, **Dilute** — so it's
  obvious which task is which and where to enter details. Each tab is self-contained.
- New **Normalize** task (plate → plate): enter each library's well + concentration (nM or
  ng/µL) and a target; exports `Normalization_DNA.csv` (library → output plate, same well) +
  `Normalization_Buffer.csv` (buffer from the reservoir at position "1"), matching the
  Eppendorf normalization template exactly. Over-concentrated libraries are flagged to
  pre-dilute first.

## v14 — run dilutions on the pooling script
- The standalone dilution calculator can now **export epMotion worklists**
  (`dilution_DNA.csv` = stock, `dilution_Buffer.csv` = diluent) in the same Rack-1
  format as the pooling templates, so a single-step dilution runs on the existing
  pooling script as a separate run. Samples are auto-assigned wells in list order;
  serial (multi-step) dilutions are excluded with a warning (each step needs its own
  run). Buffer is drawn from Rack 1, position "1", matching the Eppendorf templates.

## v13 — clearer Plate / Tube layout labels
- Renamed the layout options to **"Tube — pool everything into one tube"** and
  **"Plate — each sample in its own well"** (the old `one-tube` / `normalize` values
  are unchanged under the hood). The Plate layout reproduces the Eppendorf
  DNA.csv/Buffer.csv template structure (all Rack 1); the Tube layout pools into a
  separate destination rack.
- Reworded the Buffer-rack help: it should normally match the source rack, since many
  fixed pooling scripts only use racks 1–2.

## v12 — dedicated buffer rack
- Added a **Buffer rack number** field so buffer/diluent can sit in its own tube or
  reservoir on a separate deck position instead of a well of the sample plate. The
  Buffer worklist (and the pre-dilution diluent) now source from that rack; it
  defaults to the source rack, so existing runs are unchanged.

## v11 — PoolMate user guides
- Regenerated the embedded **detailed PDF guide** and the standalone guide PDFs
  under the PoolMate name (`PoolMate_User_Guide.pdf`,
  `PoolMate_Detailed_User_Guide.pdf`), refreshed to cover the per-row dilution
  overrides and the mass-mode counter. Removed the old `epMotion_*` guide PDFs.

## v10 — PoolMate rebrand + per-row dilution overrides
- Renamed the app to **PoolMate** (UI title, header, user guide, and generated
  worklist header). References to **epMotion** are kept where they mean the
  actual robot or its worklist files.
- The standalone dilution calculator's **min transfer, max well/tube capacity,
  and rounding** are now **per-row overrides** that fall back to shared
  defaults — joining target and final volume, which were already per-row.

## v9 — persist done-checks with the run
- Done-checks are now saved inside the run, so **Save run / Open run** and the
  unsaved-session **recovery banner** restore your pipetting progress.
- A plain page reopen still starts fresh (checks cleared); they only come back
  when an earlier run is loaded.

## v8 — dilution tubes + done checklist
- The standalone dilution calculator now shows a **tube per sample** (DNA vs
  buffer as proportional layers; one mini-tube per serial step) with volumes.
- Added a **Done** checklist: tick off each dilution tube and each pooling-table
  row as you pipette, with a live "✓ X / N done" progress badge.

## v7 — tube pool preview
- Added a **Plate / Tube** toggle to the pool preview card.
- New dynamic **single-tube graphic**: an Eppendorf that fills with one
  translucent, labeled colour band per sample (bottom = first sample), with a
  matching colour legend — a visual of what goes into a manually- or
  robot-pooled tube. Updates live as samples are added.

## v6 — section + whole-page clearing
- Bottom **New / clear** button now clears the *entire* page, including the
  standalone dilution section.
- Added a **Clear section** button to each input section.

## v5 — multi-sample dilution list
- Standalone dilution calculator became a **sample list**: per-sample stock with
  shared target/volume defaults, combined dilution table, per-sample serial
  steps, total diluent for the batch, and a downloadable list CSV.
- Relabeled the well limit to "Max well/tube capacity".

## v4 — serial dilution fixes + standalone calculator
- **Fixed** dilution/pooling execution order: dilution is now a separate ordered
  `Dilution.csv` that runs first (robot mixes each well); pooling then sources
  from the diluted wells. (Previously dilution rows were merged into the pooling
  worklists, which the robot couldn't execute in the right order.)
- Unified the max-well default to 200 µL.
- Added the standalone dilution calculator (single sample), nM and ng/µL.
- Fixed a `fmt()` bug that stripped trailing zeros from integers (2500 → 25).

## v3 — serial dilution
- Auto serial-dilution steps for over-concentrated samples (equal split factor,
  chained wells, editable destination wells).

## v2 — fresh-start + recovery
- Blank start on every open (no silent auto-restore), with a dismissible
  recovery banner for unsaved previous sessions.
- Save-run button, unsaved-changes guard, and a fix so exported CSVs re-import
  cleanly (parameters block no longer parsed as samples).

## v1 — enhanced app
- Plate map, workflow modes, min-volume solver, post-rounding CV report, tip
  selection, run metadata, direct-nM input, replicate-read averaging, embedded
  PDF guide.

## v0 — original
- `pool.html`: first browser version (equimolar pooling + epMotion CSV export),
  mirroring the Python tools.
