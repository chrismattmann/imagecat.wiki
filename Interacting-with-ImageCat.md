## URLs

ImageCat is one Solr 10 process (two cores) plus Mnemosyne Avro File Manager / Workflow / Resource Manager and Tomcat 9 for the webapps.

| What | URL |
| --- | --- |
| Vue OPSUI | http://localhost:8080/opsui/ |
| PCS health | http://localhost:8080/pcs/services/health/report |
| Workflow instances | http://localhost:8080/pcs/services/workflow/instances?status=ALL&page=1 |
| IngestInPlace only | http://localhost:8080/pcs/services/workflow/instances?status=ALL&page=1&workflow=urn:memex:IngestInPlaceWorkflow |
| Solr OCR core | http://localhost:8983/solr/imagecat |
| Solr File Manager catalog | http://localhost:8983/solr/oodt-fm |

On the CHIPOTLE live box, File Manager / Workflow / Resource Manager are **9100 / 9101 / 9102** so they do not collide with DRAT on 9000/9001.

The old Wicket OPSUI, Solr-in-Tomcat on 8081, `imagecatdev` / `imagecatoodt` cores, and Solr Cell `/update/extract` are gone.

## Job dirs

Each PGE run is a directory you can re-execute:

- Chunker: `$OODT_HOME/data/jobs/chunker/<millis>/`
- IngestInPlace (OCR): `$OODT_HOME/data/jobs/crawl/<millis>/`  
  Watch `logs/IngestInPlace.*.log` for `Indexed: N  Failed: 0`.
- Optional re-OCR task: `$OODT_HOME/data/jobs/ocr/<millis>/`

Chunk files themselves land in `$OODT_HOME/data/archive/chunks/<n>/filelist_chunk_n.txt` and are cataloged as **ChunkList**. The images are **not** copied into the archive; OCR reads the original paths.

## Flow

1. `bin/chunker` → dynWorkflow `urn:memex:Chunker` → `chunk_file.py`.
2. PGE crawler ingests each chunk as ChunkList, action `TriggerPostIngestWorkflow` sends event `ChunkListIngest`.
3. That event starts `urn:memex:IngestInPlaceWorkflow` → `imagecat-ocr.py` → Solr `imagecat`.

OPSUI Instances always shows the dyn Chunker run *and* IngestInPlace. An empty Instances page means chunker was never fired (for example OCR was run by hand against Solr).
