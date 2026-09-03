If a chunk's OCR pass misses paths (spaces in filenames used to do this; the Python 3 OCR script handles them), run:

```bash
$IMAGECAT_HOME/bin/imagecat check
```

That submits `urn:imagecat:CheckFailedTask`, waits for it, and prints the result. It compares each ChunkList path against Solr `imagecat`.

**This CTCEU run was clean:** `Num Missed : [0]`. When nothing is out, it does **not** write a missed-chunk file.

| What | Where |
| --- | --- |
| Job | `$IMAGECAT_HOME/data/jobs/check_failed/<millis>/` |
| Log (`Num Missed`, chunk file) | `…/logs/CheckFailed.*.log` |
| Progress | `…/output/.progress` (`check N/total`) |
| Missed paths (only if count > 0) | `…/output/filelist_chunk_N_missed.txt` |

Those `*_missed.txt` files ingest like any other chunk (`TriggerPostIngestWorkflow`). `bin/check_failed` is still the low-level submit if you want the workflow id only.
