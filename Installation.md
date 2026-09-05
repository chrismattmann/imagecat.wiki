## Build

Mnemosyne 1.11.0 must already be in the local Maven repo.

```bash
git clone https://github.com/chrismattmann/imagecat.git
cd imagecat
mvn -B package
tar xzf distribution/target/oodt-distribution-0.1-bin.tar.gz
cd <unpacked>
export IMAGECAT_HOME=$PWD
export OODT_HOME=$IMAGECAT_HOME
bin/imagecat setup          # .venv (OCR, CLIP, Keras Lens) + Vue build
```

`auto/install.sh` still does the same Maven package + unpack into `../deploy`. Prefer the commands above if you already have a live tree.

`bin/setenv.sh` sets `IMAGE_SPACE_HOME=$IMAGECAT_HOME/imagespace` and `IMAGE_SPACE_DATA=$IMAGECAT_HOME/data/imagespace`. You do not set those by hand unless you are pointing at a custom tree.

## Ports

Defaults (a dedicated box): File Manager **9000**, Workflow **9001**, Resource Manager **9002**, Tomcat **8080**, Solr **8983**, ImageSpace **8090**.

If DRAT (or anything else) already owns 9000/9001, set `FILEMGR_PORT` / `WORKFLOW_PORT` / `RESMGR_PORT` in `bin/setenv.sh` before start. Git ImageCat stays on 9000.

`OODT_HOME` must be set to the unpack directory. PGE job dirs, the Lucene instance repo, and ImageSpace indexes are `$OODT_HOME/data/...`.

## Start

```bash
bin/imagecat start
```

That starts File Manager, Workflow Manager, Resource Manager, Tomcat 9, Solr 10 (own Jetty, not a war), and ImageSpace (FastAPI on **8090**, same idea as Solr — not a WAR). `bin/oodt start` is the same launcher.

- OPSUI: http://localhost:8080/opsui/
- ImageSpace: http://127.0.0.1:8090/
- Solr OCR: http://localhost:8983/solr/imagecat
- Solr FM catalog: http://localhost:8983/solr/oodt-fm

`bin/imagecat stop` stops all of the above, including ImageSpace.

Then see [How to Run](How-to-Run) (`imagecat index`), [Re-running](Re-running) (`imagecat reset`), and [Command line](Command-line) for every subcommand.
