If a chunk's OCR pass misses paths (spaces in filenames used to do this; the Python 3 OCR script handles them), run:

```bash
$IMAGECAT_HOME/bin/imagecat check
# or
$OODT_HOME/bin/check_failed
```

That submits `urn:imagecat:CheckFailedTask`. It compares ChunkList paths against Solr `imagecat` and writes `*_missing.txt` chunks for whatever is still out, then those ingest like any other chunk.
