## Why

Every object of a type sits in one directory. The maintainer's `intentions/` directory reached 569 files in four months, hosted listings stop at 1,000, and git rewrites the directory's whole tree object on every commit that touches a file in it. `derive-occurrences` slows the growth to about 40 files a month but doesn't end it, because nothing is deleted. That change already needs `intentions/0.3`, so moving files now costs one migration instead of two.

DKF, episodes and technes already file objects by month. This change adopts the directories and leaves out sealing and the segmented index, which depend on old files staying as they are.

## What Changes

- **BREAKING: objects are filed by month.** Under `intentions/0.3` an object's path is `<type>/<YYYY-MM>/<id>.yaml`, where the month is the UTC month its id was minted in. The rule is the same for all five types.
- **A path never changes.** It comes from the id alone, so editing a window, placing or retiring an object moves nothing.
- **No month is sealed.** Any object can be edited in any month, and a late branch can add a file to an old one. `index.yaml` stays a single file.
- **A file in the wrong directory is an error, and is still read.** Ignoring it would hide a plan from resolution.
- **Migration moves the files.** It changes no file's content, and running it again on a 0.3 workspace moves any that a late branch left behind.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `object-model`: file storage gains the month directory, a new requirement covers misplaced files, and migration from 0.2 moves files.

## Impact

- Depends on `derive-occurrences`, which introduces `intentions/0.3` and its migration. Archive that change first.
- README: File Layout, Identifiers, Migration, Validation, Status, and the path in the RESOLUTION example.
- intentions-cli: one path function, the loader, `index`, `migrate`, `validate`.
- Anything that builds or globs object paths, including intentions-bench fixtures and reviewers' scripts.
- Open branches: one written before migration adds files at the old path and needs `migrate` run on it after merging.
