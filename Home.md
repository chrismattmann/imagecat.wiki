Welcome to ImageCat, a RADiX overlay on [Mnemosyne](https://github.com/chrismattmann/mnemosyne) 1.11.0.

The pipeline is: **chunk a file list → ingest the chunk into the File Manager → OCR the images into Solr (Paddle/RapidOCR) → Tika metadata Jaccard → increment ImageSpace CLIP / fg / bg**.

OPSUI (`/opsui/`) is the job console. ImageSpace (`:8090`) is the analyst desktop (search, CLIP similar, fg/bg, Keys/Vals, Lens, tray). `bin/imagecat start` brings both up; `bin/imagecat index <dir> [dir...]` is the ingest.

# Getting started

1. [Pre-Requisites](Pre-Requisites) and [Installation](Installation) — JDK 21, Maven 3, `bin/imagecat setup`
2. [How to Run](How-to-Run) — `bin/imagecat start` then `bin/imagecat index`
3. [Interacting with ImageCat](Interacting-with-ImageCat) — ImageSpace, OPSUI, Solr
4. [Re-running](Re-running) — `bin/imagecat reset` before the next collection
5. [Command line](Command-line) — every `bin/imagecat` subcommand

This ImageSpace is new work inspired by NASA JPL's efforts on the DARPA MEMEX program.

# Commands

| Command | What it does |
|---|---|
| `imagecat setup` | Create `.venv` and build the ImageSpace UI |
| `imagecat start` / `stop` | Start or stop this ImageCat (not DRAT) |
| `imagecat index <dir> [dir...]` | Copy JPGs (nested paths kept), then OCR, Jaccard, CLIP, fg/bg. **Adds**; does not reset |
| `imagecat status` | Solr counts, capabilities, current task |
| `imagecat reset [--yes] [--lenses]` | Empty the catalog and jobs. Staging stays. Lenses stay unless `--lenses` |
| `imagecat check` | Compare chunk lists to Solr; print what is still out |
| `imagecat help` | The same table, from the binary |

Full flags and examples: [Command line](Command-line).
