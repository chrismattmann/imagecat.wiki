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
bin/imagecat-setup
```

`auto/install.sh` still does the same Maven package + unpack into `../deploy`. Prefer the commands above if you already have a live tree.

## Ports

Defaults (a dedicated box): File Manager **9000**, Workflow **9001**, Resource Manager **9002**, Tomcat **8080**, Solr **8983**.

If DRAT (or anything else) already owns 9000/9001, set `FILEMGR_PORT` / `WORKFLOW_PORT` / `RESMGR_PORT` in `bin/setenv.sh` before start. The CHIPOTLE live stack uses **9100 / 9101 / 9102**.

`OODT_HOME` must be set to the unpack directory. PGE job dirs and the Lucene instance repo are `[OODT_HOME]/data/...`.

## Start

```bash
bin/oodt start
```

That starts File Manager, Workflow Manager, Resource Manager, Tomcat 9, and Solr 10 (own Jetty, not a war).

- OPSUI: http://localhost:8080/opsui/
- Solr OCR: http://localhost:8983/solr/imagecat
- Solr FM catalog: http://localhost:8983/solr/oodt-fm

Then see [How to Run](How-to-Run).
