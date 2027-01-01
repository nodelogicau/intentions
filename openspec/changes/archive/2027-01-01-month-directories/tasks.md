## 1. Specs

- [x] 1.1 Confirm `derive-occurrences` is archived, and that the MODIFIED migration block still matches its text
- [x] 1.2 `openspec validate month-directories --strict`

## 2. README

- [x] 2.1 File Layout: the tree with month directories, the path rule, that paths never change, and that no month is sealed, with the reason this differs from DKF
- [x] 2.2 Identifiers: a month directory's listing is a chronological log
- [x] 2.3 The RESOLUTION example's path comment uses its month directory
- [x] 2.4 Migration: files move unchanged, pruning comes first, and `migrate` can be run again after a late merge
- [x] 2.5 Validation section: misplaced files, one id at two paths, an id with no month
- [x] 2.6 Status: add the layout to what 0.3 breaks, and warn about scripts that glob object paths
- [x] 2.7 Reference Tool Set: the `migrate` row covers both steps

## 3. Close out

- [x] 3.1 Commit and open a pull request
- [x] 3.2 Add the layout to the intentions-cli issue for 0.3: path function, loader, `index`, `migrate`, `validate`
- [x] 3.3 Check intentions-bench and memory-workers for code that builds or globs object paths: the intentions-bench scorer and fake server do, noted on its 0.3 issue; memory-workers does not
- [x] 3.4 Archive with sync, after `derive-occurrences`
