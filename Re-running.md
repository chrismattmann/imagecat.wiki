# Re-running ImageCat

## Same folders, run again

`imagecat index` **adds**. To empty the catalog first, while the stack is up and nothing is executing:

```bash
$IMAGECAT_HOME/bin/imagecat reset --yes
$IMAGECAT_HOME/bin/imagecat index /path/to/molly /path/to/ice
```

`reset` removes runtime workflow instances, Solr cores `imagecat` and `oodt-fm`, `$IMAGECAT_HOME/data/archive` / `data/jobs`, and CLIP / fg / bg / thumbs / meta indexes. **Staging stays.** Saved lenses stay unless you pass `--lenses`.

```bash
$IMAGECAT_HOME/bin/imagecat reset --yes --lenses
```

Without `--yes` it asks `[yN]`. It refuses if IngestInPlace is still `PGE EXEC` — the workflow manager also refuses `--clearInstances` while something is executing. Do not invent pause / resume / stop; wait, then reset.

`imagecat start` / `stop` wrap `bin/oodt` for this tree only. They do not touch DRAT.

## A different collection

```bash
$IMAGECAT_HOME/bin/imagecat reset --yes
$IMAGECAT_HOME/bin/imagecat index /path/to/other /path/to/more
```

Or skip reset and `index` the new folders on top of what is already in Solr.

## Low-level clear

The dispatcher calls this; you usually should not:

```bash
$IMAGECAT_HOME/workflow/bin/wmgr-client --url $WORKFLOW_URL \
  --operation --clearInstances --force
```

That only blanks OPSUI’s instance list. Solr, File Manager, CLIP, and lenses stay. Use `imagecat reset` for a catalog-level wipe.
