## 1. Specs

- [ ] 1.1 Confirm `derive-occurrences` is archived, and that the MODIFIED migration block still matches its text
- [ ] 1.2 `openspec validate month-directories --strict`

## 2. README

- [ ] 2.1 File Layout: the tree with month directories, the path rule, that paths never change, and that no month is sealed, with the reason this differs from DKF
- [ ] 2.2 Identifiers: a month directory's listing is a chronological log
- [ ] 2.3 The RESOLUTION example's path comment uses its month directory
- [ ] 2.4 Migration: files move unchanged, pruning comes first, and `migrate` can be run again after a late merge
- [ ] 2.5 Validation section: misplaced files, one id at two paths, an id with no month
- [ ] 2.6 Status: add the layout to what 0.3 breaks, and warn about scripts that glob object paths
- [ ] 2.7 Reference Tool Set: the `migrate` row covers both steps

## 3. Close out

- [ ] 3.1 Commit and open a pull request
- [ ] 3.2 Add the layout to the intentions-cli issue for 0.3: path function, loader, `index`, `migrate`, `validate`
- [ ] 3.3 Check intentions-bench and memory-workers for code that builds or globs object paths, and open issues where found
- [ ] 3.4 Archive with sync, after `derive-occurrences`
