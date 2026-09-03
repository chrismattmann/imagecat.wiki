Welcome to ImageCat, a RADiX overlay on [Mnemosyne](https://github.com/chrismattmann/mnemosyne) 1.11.0.

The pipeline is: **chunk a file list → ingest the chunk into the File Manager → OCR the images into Solr (Paddle/RapidOCR) → Tika metadata Jaccard → increment ImageSpace CLIP / fg / bg**.

OPSUI (`/opsui/`) is the job console. ImageSpace (`:8090`) is the analyst desktop (search, CLIP similar, fg/bg, Keys/Vals, Lens, tray). `bin/imagecat start` brings both up; `bin/imagecat index <dir> [dir...]` is the ingest.

Start at [Pre-Requisites](Pre-Requisites) and [Installation](Installation). Tesseract, Solr 4, Wicket OPSUI, Apache OODT 0.9, and Docker-as-install are gone — see [What is in / out](https://github.com/chrismattmann/imagecat/blob/master/docs/WHAT-IS-IN.md) and [Old](Old).

This ImageSpace is new work inspired by NASA JPL's efforts on the DARPA MEMEX program.

