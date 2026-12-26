# Contributing

Thank you for wanting to make this dataset better.

This repository is a snapshot of the files CastleMap builds from Wikidata. The rows are not edited by hand, so a pull request that changes the CSV file or the GeoJSON cannot be merged: the next build would overwrite it.

## A landmark is wrong or missing

Fix it at the source, and every project that reads Wikidata gets the fix, this one included:

1. Open the landmark's item on Wikidata (the `qid` column is its ID).
2. Correct the statement that is wrong: what the building is (P31), its coordinates (P625), its inception (P571), its country (P17) or its image (P18), with a reference where you have one.
3. The next build of the site picks it up, and the next snapshot here carries it.

A castle that is not on the map at all: open an issue with its Wikidata ID or its Wikipedia article. The dataset is a selection and not every castle: a landmark needs exact coordinates, a photograph on Wikimedia Commons and a Wikipedia article.

## Anything else

Open an issue: a column that is unclear, a file that does not load, a question about the licence. Please name the file and the row (the `qid` is enough).
