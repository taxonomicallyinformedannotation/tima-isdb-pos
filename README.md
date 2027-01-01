# tima-isdb-pos

In silico spectral library (ISDB) in positive ion mode for
[tima](https://github.com/taxonomicallyinformedannotation/tima), prepared from
<https://doi.org/10.5281/zenodo.5607185>. The negative mode library is in
[tima-isdb-neg](https://github.com/taxonomicallyinformedannotation/tima-isdb-neg).

`tima` downloads `wikidata_5607185_pos.rds` from the `main` branch, so the file
must keep its name. Using the prepared file saves more than one hour on a first
build.

The file (1.1 GB) is stored with Git LFS. To get it from a clone:

```sh
git lfs install
git lfs pull
```
