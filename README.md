<div align="center">

<img src="assets/icon-192.png" width="96" alt="PoolMate logo: three drops flowing into one tube" />

# PoolMate

**Plan library pools, normalizations, dilutions and flow-cell loading, then pipette them by hand or let an Eppendorf epMotion do it.**

[![Open the app](https://img.shields.io/badge/Open%20the%20app-akmartian.github.io%2Fpoolmate-1f6fd1?style=for-the-badge)](https://akmartian.github.io/poolmate/)

[![Release](https://img.shields.io/github/v/release/AKMARTIAN/poolmate?color=1f6fd1)](https://github.com/AKMARTIAN/poolmate/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Runs in your browser](https://img.shields.io/badge/runs%20in-your%20browser-informational)
![No install](https://img.shields.io/badge/no-install-success)
![epMotion 5073t · 5075t](https://img.shields.io/badge/epMotion-5073t%20%C2%B7%205075t-555)

</div>

---

## What it is

PoolMate is a single-page web app for the arithmetic between quantification and the sequencer.
Enter what you measured; it works out every volume, then gives you the result in whichever form you need:

- **an epMotion protocol** (`.export52`) that imports straight into epBlue, with a deck setup sheet, or
- **steps to pipette by hand**, as a printable bench sheet, a text file or a checklist on your phone.

Both come from the same calculation. Nothing is installed and nothing you type leaves your computer.

**Use it now:** <https://akmartian.github.io/poolmate/>

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/00_showcase_dark.png" />
  <img src="screenshots/00_showcase_light.png" alt="PoolMate at a glance: the epMotion 5075t deck, the bench checklist on a phone, a pool of eight libraries with every volume and the tube to load, and a normalization written out as steps to pipette by hand" />
</picture>

More screenshots, in light and dark, are in [`screenshots`](screenshots/README.md).

## Features

- **Pool** from the endpoint: say what has to be in the tube at the end (4 nM in 50 µL, say) and PoolMate works out how strong to pool, whether one tube will do or a second dilution is needed, and which tube is the one you load. Or pool to a set concentration, a total or per-sample amount, or an equal volume from each.
- **Concentrations as measured:** ng/µL with a fragment size, pg/µL, or nM. A **share** per library makes a pool deliberately uneven (80/20, or 4 and 1).
- **Normalize** every library to one concentration, or **Dilute** each sample to its own target and volume. Anything too strong for one step is diluted in stages, each mixed before the next draws from it.
- **Load** an Oxford Nanopore or Illumina flow cell from one pool or several, with presets from the kit handbooks.
- **By hand:** choose **Me, by hand** and you get no deck and no protocol, just the steps. Every tube is named by what goes in it (`LIB04-D1`, `LIB04-N`, `POOL`, `LOAD`), the buffer goes in first, and nothing falls below the smallest volume you pipette.
- **For the epMotion:** a protocol for the **5073t** or **5075t**, a drag-and-drop deck, a setup sheet, and checks before export (tips on the deck, labware where the steps expect it, nothing shaken while hot). Worklist CSVs too, from the same plan.

### Take it to the lab

| Output | Use it for |
|---|---|
| **Bench sheet (PDF)** | Print or file it: numbered steps with tick boxes and operator, date and checked-by lines. |
| **Text file (.txt)** | A lab notebook, an ELN or an email. |
| **Phone checklist** | Tick each step off at the bench. It keeps your place if the screen locks, and can be saved as a page of its own. |
| **epMotion protocol (.export52)** | Import into epBlue and run. Needs your instrument set up first (below). |
| **Deck setup sheet** | What goes where on the deck, and what to load into each tube. |

## Quick start

**By hand (no robot, nothing to set up):**

1. Open **<https://akmartian.github.io/poolmate/>**.
2. Pick the job (**Pool**, **Normalize** or **Dilute**), then **Me, by hand** under *Who pipettes?*.
3. Enter your samples and what you want. The steps appear as you type.
4. Open the **Bench sheet** tab to print it, download it, or open the checklist.

**With an epMotion:** set your instrument up once (below), then build the run the same way and download the `.export52` from **Review & export**.

## Set up your instrument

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
| `assets/` | The logo and icons. |
| `screenshots/` | The pictures on this page, in light and dark ([list](screenshots/README.md)). |

## Not affiliated with Eppendorf

PoolMate is an independent tool. It is not affiliated with, endorsed by or supported by
Eppendorf. Eppendorf, epMotion and epBlue are trademarks of Eppendorf SE. The labware library
a protocol uses comes from your own instrument's export and stays in your browser; PoolMate
does not distribute it.

## License

MIT — see `LICENSE`. Provided as is, without warranty: you are responsible for checking every
protocol before it runs on your instrument.
