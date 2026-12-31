<!-- DO NOT EDIT. Published from hyperi-io/hyperi-licensing public/licensing/LAYOUT.md. Change it there: the next sync overwrites edits made here. -->
# Where licence files go in a HyperI repository

A repository's own licence sits in its root. The licence of each third-party part copied into it sits in `LICENSES/`, or beside the part when it was copied in whole.

## What each file does

| Path | What it does |
|---|---|
| `LICENSE` | The permission: what you may do with the repository, and on what terms. Apache-2.0 and MIT are the standard text. BUSL-1.1 has our parameters and the Affiliate and Australia annexures in the same file |
| `NOTICE` | The credits: who holds the copyright, and which third-party parts are inside. It grants nothing |
| `LICENSES/<component>-<SPDX-id>.txt` | One licence text of one third-party component |
| `LICENSES/<component>-NOTICE` | The NOTICE that component ships, copied as it is |
| `third_party/<pkg>/` | A component copied in whole, with its own LICENSE and NOTICE left in place |
| `COMMERCIAL.md` | When a BUSL-1.1 product needs a commercial licence |
| `AI-TRAINING-POLICY.md` | The AI training terms of a BUSL-1.1 product, separate from its LICENSE |

LICENSE and NOTICE are in the root because that is where people, GitHub and packaging tools look. Kafka, Spark and Vector do the same.

The folder is only for code and data copied into the repository. A dependency the build fetches is listed in the `THIRD-PARTY-NOTICES` file that ships with a release.

## Example

A repository that copies in one MIT file and one modified Apache-2.0 folder:

```text
LICENSE
NOTICE
LICENSES/
  fastparse-MIT.txt
  ringlog-Apache-2.0.txt
  ringlog-NOTICE
src/
  fastparse.rs
  ringlog/
```

Its NOTICE:

```text
exampled
Copyright 2026 HYPERI PTY LIMITED

Third-party components

fastparse 1.4.0 (https://example.com/fastparse), MIT
  Files: src/fastparse.rs
  Licence: LICENSES/fastparse-MIT.txt

ringlog 0.6.6 (https://example.com/ringlog), Apache-2.0, modified
  Files: src/ringlog/
  Licence: LICENSES/ringlog-Apache-2.0.txt
  Notice: LICENSES/ringlog-NOTICE
```

## Checking a repository

| Command | What it does |
|---|---|
| `hyperi-ci licenses check` | Compares the repository with this page and writes nothing |
| `hyperi-ci licenses align` | Fixes what differs. It never changes the licence itself |
| `hyperi-ci licenses add` | Does steps 3 to 5 below for one component |

What `align` can't settle, it lists by file and line.

## Adding a component

1. Check that its licence is one we can ship.
2. Keep the licence header on each copied file. In a modified Apache-2.0 file, add a line at the top that says it was changed.
3. Copy its licence text to `LICENSES/<component>-<SPDX-id>.txt`, with its copyright line. A component under two licences has two files. One copied in whole under `third_party/` keeps its own files instead, so skip this step and the next.
4. If it ships a NOTICE, copy that to `LICENSES/<component>-NOTICE`.
5. Add it to NOTICE: its name and version, its licence, the files it covers and where its text is. For MPL-2.0, add where to get the source of the version we ship, our changes included.

Two components under the same licence have a file each, because each MIT or BSD text has its own copyright line.

## What a release ships

A crate, wheel, binary or container image ships LICENSE, NOTICE where the repository has one, and the text and NOTICE of every component in it. A BUSL-1.1 product also ships COMMERCIAL.md and AI-TRAINING-POLICY.md.

- Rust: in a workspace, each file is linked from `crates/<name>/` to the root one. A crate that holds only some of the components has its own NOTICE and a real `LICENSES/` instead. A crate with an `include` list names the files in it. `cargo package --list` shows what ships.
- Python: `[project] license-files` lists them, such as `["LICENSE", "NOTICE", "LICENSES/*"]`. A product adds `"COMMERCIAL.md"` and `"AI-TRAINING-POLICY.md"`, and a component copied in whole adds `"third_party/<pkg>/LICENSE"` and its NOTICE. List only what exists, because Python's packaging rules make a pattern that matches no file an error. The file list of the built wheel shows what ships.
- npm: a package has its own copy of each file, because npm leaves links out. `npm pack --dry-run` shows what ships.

## Which repositories differ

| Repository | Difference |
|---|---|
| Apache-2.0 | Always has a NOTICE |
| MIT or BUSL-1.1, no third-party parts | Needs no NOTICE and no `LICENSES/` |
| A fork | Keeps its upstream's layout |

<details><summary>Agent</summary>

- NEVER change LICENSE, COMMERCIAL.md, AI-TRAINING-POLICY.md or the HYPERI copyright line in NOTICE. Propose the change to the person you work for
- DO: run `hyperi-ci licenses align` to bring a repository to this page, never a hand edit
- DO: add a component's text, its NOTICE and its entry in NOTICE in the same commit as the copied code
- TRAP: a licence text written from memory -> `hyperi-ci licenses add --from` the component's own release, because the copyright line is part of it
- TRAP: one `LICENSES/MIT.txt` for several components -> one file each
- DO: read the packed file list before a release, not only the repository

</details>
