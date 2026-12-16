# PoolMate

**PoolMate** plans library pools, normalisations, dilutions and flow-cell loading, and writes
the **Eppendorf epMotion** protocol that does the liquid handling: an `.export52` that imports
straight into epBlue, plus a printable deck setup sheet and a bench checklist. It runs in your
browser: **no install, no server, and nothing you type or load leaves your computer.**

## ▶ Use it now

**https://akmartian.github.io/poolmate/**

Any modern browser (Chrome, Edge, Safari, Firefox). It supports the **epMotion 5073t** and
**epMotion 5075t**, and works without a robot too.

## No robot? Use it as a calculator

Pick the job (pool, normalize or dilute), then under **Who pipettes?** choose **Me, by hand**.
The deck, the instrument and the protocol disappear; you enter what you measured and what you
want, and get the steps to pipette in order:

- every tube named by what goes in it (`LIB4-D1`, `LIB4-N`, `POOL`, `LOAD`), never a position;
- buffer first, then sample, with the mix after each one;
- nothing below the **smallest volume you will pipette** (1 µL unless you change it). Anything
  smaller is diluted first or the pool is scaled up, as you choose;
- the **Bench sheet** tab prints it, or saves it as a PDF, with tick boxes and sign-off lines,
  downloads it as a plain `.txt`, or opens it as a checklist for your phone.

The numbers come from the same calculation the robot protocol uses. With the same inputs and
the same smallest volume, the two give the same volumes.

## Set up your instrument first

PoolMate opens on two **example instruments**, an example 5073t and an example 5075t. You can
plan anything with them: pools, dilutions, worklists, the setup sheet and the checklist.

To write an `.export52`, PoolMate needs two things only your own instrument can give it: its
**worktable ID** and its **labware library**. So, once:

1. In epBlue, export any protocol that has been on your instrument as an `.export52`.
2. In PoolMate, press **Set up your instrument** and choose that file. It reads the model, the
   worktable ID, the labware library, the deck the method used and the ThermoMixer position.
3. Confirm what one file cannot show: tick every **tempered position** your instrument has,
   check the ThermoMixer position, and give it a name.

It is kept in your browser. **Export instrument file** saves it as a
`.poolmate-instrument.json`, so one person can set up a lab's machines and everyone else loads
that file with the same button.

## What it does

- **Pool** — from the endpoint (what has to be in the tube at the end, and each library's
  share of it) or for a fixed pooling script. Concentrations in ng/µL with fragment size, or
  nM; a per-library share makes a pool deliberately uneven. A library too strong for one
  dilution step is diluted in stages, each mixed before the next draws from it.
- **Normalize** and **Dilute** — every library to one concentration, or each sample to its
  own target, with serial steps where one is not enough.
- **Load** — what to put on an Oxford Nanopore or Illumina flow cell, from one pool or
  several, with the bench steps.
- **Bead clean-up and master mix** — column workflows on the plate, built from menus.
- **Checks before export** — volumes inside a tool that is on the deck, labware where the
  steps expect it, nothing shaken while hot, no liquid into a column you marked as used.
- **Take to the lab** — the whole job as a tick-off checklist, as a PDF sheet or a page of
  its own for a phone at the bench.
- **Worklists** — `DNA.csv`, `Buffer.csv` and the rest, from the same plan as the protocol.

## Before you trust a run

- **Check every protocol in epBlue's simulation before running it**, and watch the first run
  of anything new with material you can afford to lose.
- Not yet run on an instrument: pooling with the dilutions done inside the run, the 3-trough
  reservoir rack on the 5075t, and tempering below 10 °C on the 5073t. PoolMate flags each one.
- Presets are starting points. Check volumes and concentrations against your own kit SOP.

## At the instrument

1. Import the `.export52` in epBlue.
2. Set the deck up exactly as the setup sheet shows; take the caps off the tubes and empty
   the liquid waste.
3. At run setup, choose **automatically detect tools**, and enter the sample count from the
   sheet when asked.
4. If epBlue reports an error at a command number, find that row in the walkthrough on the
   Review tab; the numbers match.

## Repository layout

| Path | What it is |
|------|------------|
| `index.html` | The app (what GitHub Pages serves). Built from source kept elsewhere; do not edit it by hand. |
| `builder/` | Redirects the old Protocol Builder address to the app. |
| `versions/` | Archived earlier versions. `PoolMate_v28.html` is the last of the standalone planner and still runs. |
| `CHANGELOG.md` | Every version. A new version heading here tags and releases itself. |
| `Buffer.csv`, `DNA.csv` | The epMotion worklist templates the worklists match. |
| `*.pdf` | User guides (written for v28). |

## Not affiliated with Eppendorf

PoolMate is an independent tool. It is not affiliated with, endorsed by or supported by
Eppendorf. Eppendorf, epMotion and epBlue are trademarks of Eppendorf SE. The labware library
a protocol uses comes from your own instrument's export and stays in your browser; PoolMate
does not distribute it.

## License

MIT — see `LICENSE`. Provided as is, without warranty: you are responsible for checking every
protocol before it runs on your instrument.
