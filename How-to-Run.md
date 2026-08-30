## Copy images locally, then chunk

The File Manager catalogs **chunk files** (lists of paths). OCR reads those paths, so the images must exist where the list says they do. Copy a batch off the brick (or any archive) onto the machine, then build a one-path-per-line list.

```bash
export IMAGECAT_HOME=/path/to/imagecat   # live tree
export OODT_HOME=$IMAGECAT_HOME
. $OODT_HOME/bin/setenv.sh               # ports, JAVA_HOME, .venv

mkdir -p $OODT_HOME/data/staging/images
# example: Raj stills on CHIPOTLE_BRICK
cp /Volumes/CHIPOTLE_BRICK/data/memex/raj_images/Images\ for\ Chris/*.jpg \
   $OODT_HOME/data/staging/images/

find $OODT_HOME/data/staging/images -type f \( -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.png' \) \
  | sort > $OODT_HOME/data/staging/image-list.txt

$OODT_HOME/bin/chunker $OODT_HOME/data/staging/image-list.txt
```

`bin/chunker` submits a **dynamic workflow** whose only task is `urn:memex:Chunker`. That PGE splits the list (default 50 000 paths per chunk), ingests each `filelist_chunk_N.txt` as product type **ChunkList**, and the crawler action `TriggerPostIngestWorkflow` fires event `ChunkListIngest` → **IngestInPlace**.

IngestInPlace copies the chunk to a job dir and runs `pge/bin/imagecat-ocr/imagecat-ocr.py` (TrOCR by default) into Solr core `imagecat`.

Do **not** `source bin/imagecatenv.sh` if `setenv.sh` already set the ports — the old helper used to force 9000/9001 and would talk to DRAT on a shared box.

## What you should see

In OPSUI → Instances:

1. A **Dynamic Workflow-… / Chunker** instance going QUEUED → STARTED → FINISHED.
2. An **IngestInPlace** instance per chunk, with `productName` = `filelist_chunk_0.txt`.

Catalog → **ChunkList** `numProducts` increments. Solr `imagecat` `numFound` grows by the number of images in the chunk.

A 20-image Raj sample on the live stack: Chunker ~1s, IngestInPlace ~13s, 20/20 indexed.

Then see [Interacting with ImageCat](Interacting-with-ImageCat) and [Check for Failed Ingestions](Check-for-Failed-Ingestions).
