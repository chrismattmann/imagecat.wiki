## Copy images locally, then chunk

The File Manager catalogs **chunk files** (lists of paths). OCR reads those paths, so the images must exist where the list says they do. Copy a batch off the brick (or any archive) onto the machine, then build a one-path-per-line list.

```bash
export IMAGECAT_HOME=/path/to/imagecat   # live tree
export OODT_HOME=$IMAGECAT_HOME
. $OODT_HOME/bin/setenv.sh               # ports, JAVA_HOME, .venv, IMAGE_SPACE_HOME

mkdir -p $OODT_HOME/data/staging/images
# JPGs only; skip PDFs. Keep subfolders if basenames collide.
find /path/to/images -type f \( -iname '*.jpg' -o -iname '*.jpeg' \) \
  | sort > $OODT_HOME/data/staging/image-list.txt

$OODT_HOME/bin/chunker $OODT_HOME/data/staging/image-list.txt
```

`bin/chunker` submits a **dynamic workflow** whose only task is `urn:imagecat:Chunker`. That PGE splits the list (default 50 000 paths per chunk), ingests each `filelist_chunk_N.txt` as product type **ChunkList**, and the crawler action `TriggerPostIngestWorkflow` fires event `ChunkListIngest` → **IngestInPlace**.

IngestInPlace is a four-task workflow:

1. `urn:imagecat:IngestInPlaceTask` — copies the chunk to a job dir and runs `pge/bin/imagecat-ocr/imagecat-ocr.py` (`--model paddle` / RapidOCR by default) into Solr core `imagecat`. `--model trocr` and `--model donut` remain as options (`OcrModel` on the task).
2. `urn:imagecat:IndexMetadataJaccard` — golden-set Jaccard on Tika keys/values already in Solr (`python -m server.meta`). Writes `jaccard_keys_f` / `jaccard_vals_f`.
3. `urn:imagecat:IndexImageSpace` — incremental CLIP/FAISS (`python -m server.embed --incremental`).
4. `urn:imagecat:IndexImageSpaceFgBg` — incremental fg/bg CLIP (`python -m server.embed_fgbg --incremental`; needs rembg).

`IMAGE_SPACE_HOME` is set from `setenv.sh`. Scripts skip if `imagespace/server` is missing.

Do **not** `source bin/imagecatenv.sh` if `setenv.sh` already set the ports — the old helper used to force 9000/9001 and would talk to DRAT on a shared box.

## Already have a chunk file

If `data/archive/chunks/0/filelist_chunk_0.txt` already exists (one image path per line):

```bash
$OODT_HOME/workflow/bin/wmgr-client --url $WORKFLOW_URL --operation --dynWorkflow \
  --taskIds urn:imagecat:IngestInPlaceTask urn:imagecat:IndexMetadataJaccard urn:imagecat:IndexImageSpace urn:imagecat:IndexImageSpaceFgBg \
  --metaData --key Filename filelist_chunk_0.txt --key ChunkNum 0
```

`--taskIds` is a **list**: do not quote the ids as one string.

## What you should see

In OPSUI → Instances (http://localhost:8080/opsui/#status):

1. A **Dynamic Workflow-… / Chunker** instance going QUEUED → STARTED → FINISHED (if you used `bin/chunker`).
2. An **IngestInPlace** instance per chunk (`productName` = `filelist_chunk_0.txt`) that runs OCR, then metadata Jaccard, then CLIP, then fg/bg.
3. While a PGE is executing, status **PGE EXEC** (W1) and a **progress bar** from `JobDir/.progress` (`ocr N/total`, then `jaccard`, then `encoded`, then `split` / `fg CLIP` / `bg CLIP`).

Catalog → **ChunkList** `numProducts` increments. Solr `imagecat` `numFound` grows (OCR posts in batches of 32, so Solr lags the OCR bar by up to 32). CLIP/fg/bg files land under `$OODT_HOME/data/imagespace/`.

Then see [Interacting with ImageCat](Interacting-with-ImageCat) and [Check for Failed Ingestions](Check-for-Failed-Ingestions).
