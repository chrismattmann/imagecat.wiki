`bin/imagecat` is the operator command. Every subcommand is on [Command line](Command-line). This page is the ingest.

## Point ImageCat at folders of JPGs

```bash
export IMAGECAT_HOME=/path/to/imagecat   # live tree
. $IMAGECAT_HOME/bin/setenv.sh           # ports, JAVA_HOME, .venv

$IMAGECAT_HOME/bin/imagecat start        # if it is not already up
$IMAGECAT_HOME/bin/imagecat index /path/to/molly /path/to/ice
```

That is the whole ingest. `index` copies **JPG / JPEG** files into `$IMAGECAT_HOME/data/staging/images/<folder>/`, **keeps nested paths** (so duplicate `Pic 1.jpg` names survive), writes one path list, and submits Chunker → IngestInPlace:

1. `urn:imagecat:IngestInPlaceTask` — Paddle/RapidOCR (`--model paddle`) into Solr `imagecat`. `--model trocr` and `--model donut` remain as task options.
2. `urn:imagecat:IndexMetadataJaccard` — golden-set Jaccard on Tika keys/values (`jaccard_keys_f` / `jaccard_vals_f`).
3. `urn:imagecat:IndexImageSpace` — incremental CLIP/FAISS.
4. `urn:imagecat:IndexImageSpaceFgBg` — incremental fg/bg CLIP (needs rembg).

It **adds** to the catalog. It does not reset. Pass every folder you want in this run; a later `index` of another folder appends.

`--no-wait` submits and returns so you can watch OPSUI yourself. Default is to wait and print `.progress`.

JPGs only. Skip PDFs. Do not flatten trees whose basenames collide.

```bash
$IMAGECAT_HOME/bin/imagecat status
```

Solr counts, ImageSpace capabilities (search / similar / lens / fgbg / meta), and the current task.

Do **not** `source bin/imagecatenv.sh` if `setenv.sh` already set the ports — the old helper used to force 9000/9001 and would talk to DRAT on a shared box.

## Low-level (still there)

`bin/chunker` and `wmgr-client --dynWorkflow` still work if you already have a list of absolute paths:

```bash
$IMAGECAT_HOME/bin/chunker $IMAGECAT_HOME/data/staging/image-list.txt
```

`--taskIds` is a **list**: do not quote the ids as one string.

```bash
$IMAGECAT_HOME/workflow/bin/wmgr-client --url $WORKFLOW_URL --operation --dynWorkflow \
  --taskIds urn:imagecat:IngestInPlaceTask urn:imagecat:IndexMetadataJaccard urn:imagecat:IndexImageSpace urn:imagecat:IndexImageSpaceFgBg \
  --metaData --key Filename filelist_chunk_0.txt --key ChunkNum 0
```

## What you should see

In OPSUI → Instances (http://localhost:8080/opsui/#status):

1. A **Dynamic Workflow-… / Chunker** instance going QUEUED → STARTED → FINISHED.
2. An **IngestInPlace** instance per chunk (`productName` = `filelist_chunk_0.txt`) that runs OCR, then metadata Jaccard, then CLIP, then fg/bg.
3. While a PGE is executing, status **PGE EXEC** (W1) and a **progress bar** from `JobDir/.progress` (`ocr N/total`, then `jaccard`, then `encoded`, then `split` / `fg CLIP` / `bg CLIP`).

Catalog → **ChunkList** `numProducts` increments. Solr `imagecat` `numFound` grows (OCR posts in batches of 32). CLIP/fg/bg files land under `$OODT_HOME/data/imagespace/`.

Then see [Interacting with ImageCat](Interacting-with-ImageCat), [Re-running](Re-running), and [Check for Failed Ingestions](Check-for-Failed-Ingestions).
