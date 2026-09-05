`bin/imagecat status` prints Solr counts, ImageSpace capabilities, and the current ingest task. All subcommands: [Command line](Command-line).

## URLs

ImageCat is one Solr 10 process (two cores) plus Mnemosyne Avro File Manager / Workflow / Resource Manager, Tomcat 9 for the webapps, and ImageSpace as a FastAPI sidecar.

| What | URL |
| --- | --- |
| Vue OPSUI | http://localhost:8080/opsui/ |
| ImageSpace | http://127.0.0.1:8090/ |
| PCS health | http://localhost:8080/pcs/services/health/report |
| Workflow instances | http://localhost:8080/pcs/services/workflow/instances?status=ALL&page=1 |
| IngestInPlace only | http://localhost:8080/pcs/services/workflow/instances?status=ALL&page=1&workflow=urn:imagecat:IngestInPlaceWorkflow |
| Solr OCR core | http://localhost:8983/solr/imagecat |
| Solr File Manager catalog | http://localhost:8983/solr/oodt-fm |

If another stack already owns 9000/9001, File Manager / Workflow / Resource Manager can move (e.g. **9100 / 9101 / 9102**). ImageSpace stays on **8090**. Git `bin/setenv.sh` defaults remain 9000.

The old Wicket OPSUI, Solr-in-Tomcat on 8081, `imagecatdev` / `imagecatoodt` cores, and Solr Cell `/update/extract` are gone.

## ImageSpace

Search `*` to browse. Type text for OCR / Tika (edismax on `ocr_text`, `caption`, and copy-field `text`). `ocr_text` uses Solr type `text_ocr`, so a URL overlay like `emmejihad.wordpress.com` hits `wordpress`. Click an EXIF value for a field filter (chips under the search box). **Similar** is CLIP; **FG** / **BG** are rembg+CLIP; **Keys** / **Vals** are Tika metadata Jaccard. **Lens:** mark tiles **+** (yes) and **−** (no), then **Refine** — that fits a tiny Keras head on the CLIP vectors you already have. **Save as…** writes the head under `$OODT_HOME/data/imagespace/lenses/`; **Apply a lens…** scores the current catalog with it. Click a thumb to save it to the tray; hover (or tap) the **×** to drop it.

Indexes: `$OODT_HOME/data/imagespace/{clip,fg,bg,thumbs}/`. After a CLIP job, ingest POSTs `/api/clip/reload` so 8090 picks up the new files without a restart.

Vite on **5173** is optional (`cd $OODT_HOME/imagespace/web && npm run dev`) and proxies `/api` to 8090. The distro UI is 8090 serving the built Vue.

## Job dirs

Each PGE run is a directory you can re-execute:

- Chunker: `$OODT_HOME/data/jobs/chunker/<millis>/`
- IngestInPlace (OCR): `$OODT_HOME/data/jobs/crawl/<millis>/`  
  Watch `.progress` (`ocr N/total`) and `logs/IngestInPlace.*.log` for `Indexed: N  Failed: 0`.
- CLIP: `$OODT_HOME/data/jobs/imagespace/<millis>/` (`.progress` `encoded`)
- Fg/bg: `$OODT_HOME/data/jobs/imagespace-fgbg/<millis>/` (`.progress` `split`, then `fg CLIP` / `bg CLIP`)
- Optional re-OCR task: `$OODT_HOME/data/jobs/ocr/<millis>/`

Chunk files themselves land in `$OODT_HOME/data/archive/chunks/<n>/filelist_chunk_n.txt` and are cataloged as **ChunkList**. The images are **not** copied into the archive; OCR reads the original paths.

## Flow

1. `bin/chunker` → dynWorkflow `urn:imagecat:Chunker` → `chunk_file.py`.
2. PGE crawler ingests each chunk as ChunkList, action `TriggerPostIngestWorkflow` sends event `ChunkListIngest`.
3. That event starts `urn:imagecat:IngestInPlaceWorkflow`: OCR → metadata Jaccard → CLIP → fg/bg.

OPSUI Instances always shows the dyn Chunker run *and* IngestInPlace. An empty Instances page means chunker was never fired (for example OCR was run by hand against Solr).
