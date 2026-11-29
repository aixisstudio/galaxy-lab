# galaxy-lab

galaxy-lab is a controlled GitHub automation lab maintained by aiXis Studio.
It is used to exercise pull request creation, merge behavior, branch cleanup,
commit trailers and other repository lifecycle events.

This is not an application, library or production starter template. There is
no runtime code to install. The repository is valuable because its test data
and merge history are preserved in one inspectable place.

## What is actually here

The current tree contains only small text artifacts produced by automated
pull request runs:

| Path | Contents | Evidence preserved |
| --- | --- | --- |
| `artifacts/numbered-pull-requests/` | 63 one-line files, `0.txt` through `62.txt` | Artifacts from the merged `pp0` through `pp62` pull request sequence |
| `artifacts/coauthored-pull-requests/` | `pair.txt` plus 114 one-line `pe_pe-*.txt` files | Artifacts from pull requests whose commits used `Co-authored-by` trailers |
| `docs/AUDIT.md` | Snapshot audit | Exact counts, naming patterns and operational caveats |

There are no workflows, packages, services, tests or build steps in this
repository. The automation that created the artifacts lives outside the repo.

## What the history shows

The pull request history contains three distinct fixture patterns:

1. one seed pull request named `pair PR`
2. 63 numbered pull requests named `pp0` through `pp62`
3. 121 pull requests named `pe pe-N-TIMESTAMP`, backed by commits with
   `Co-authored-by` trailers

Those patterns are consistent with controlled experiments around GitHub's
pull request and co-authored commit mechanics. In particular, they overlap
with the mechanics behind the Pull Shark and Pair Extraordinaire achievements
documented in [`github-achievements`](https://github.com/aixisstudio/github-achievements).
This repository should therefore be read as a sandbox and audit trail, not as
a software product.

## Using the lab

If you reuse this repository for another automation run:

- Treat every artifact as disposable test data.
- Never commit credentials, tokens or real user data.
- Use a unique filename prefix for each run so artifacts remain attributable.
- Prefer a fresh branch per experiment and clean up temporary branches when done.
- Close or merge every test pull request deliberately; do not leave ambiguity.
- Record non-obvious experiment goals in `docs/` before generating large batches.

## Inspecting artifacts

List the numbered pull request artifacts:

```sh
find artifacts/numbered-pull-requests -type f | sort -V
```

List the co-authored pull request artifacts:

```sh
find artifacts/coauthored-pull-requests -type f | sort -V
```

The artifact files intentionally contain tiny deterministic strings such as
`hi` or `pp-42`. Their meaning comes from their filenames, commit trailers and
pull request numbers, not from their file contents.

## Status

Active as a disposable automation lab. It is public for transparency and
repeatability, but it is not supported as a reusable software project.
