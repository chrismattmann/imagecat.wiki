Welcome to ImageCat, a RADiX overlay on [Mnemosyne](https://github.com/chrismattmann/mnemosyne) 1.11.0.

The pipeline is: **chunk a file list → ingest the chunk into the File Manager → OCR the images into Solr (Paddle/RapidOCR) → Tika metadata Jaccard → increment ImageSpace CLIP / fg / bg**.

- [Pre-Requisites](Pre-Requisites)
- [Installation](Installation)
- [How to Run](How-to-Run)
- [Interacting with ImageCat](Interacting-with-ImageCat)
- [Check for Failed Ingestions](Check-for-Failed-Ingestions)
- [What is in / out](https://github.com/chrismattmann/imagecat/blob/master/docs/WHAT-IS-IN.md)

OPSUI (`/opsui/`) is the job console. ImageSpace (`:8090`) is the analyst desktop (search, CLIP similar, fg/bg, Keys/Vals, IQR, tray). Both start with `bin/oodt start`.

Docker install, Tesseract, Solr 4, Wicket OPSUI, and Apache OODT 0.9 are gone. See WHAT-IS-IN.md.

This ImageSpace is new work inspired by NASA JPL's efforts on the DARPA MEMEX program.
