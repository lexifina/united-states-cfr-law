# Structure

The US Code of Federal Regulations in its own hierarchy: one folder per title, and in it one folder per part. 12 CFR
1026.43 (Regulation Z, ability to repay) is `title-12/part-1026/sec-0043.md` here and
`ecfr.gov/current/title-12/part-1026/section-1026.43` at the eCFR.

## Top-level folders

- `title-01/` to `title-50/`: one folder per title held (49 titles; titles are added one at a time). In each, one
  folder per part, `part-<number>` with every run of digits padded to four (9,176 parts; the largest title, 48, holds
  876):
  - `title-12/part-1026/`, `title-42/part-0410/`, `title-17/part-0240/`;
  - parts numbered with a hyphen keep it: 41 CFR part 51-1 is `title-41/part-0051-0001/`.
- `data/`: tables the tools read and write: `versions.json` (every part, its versions and their sources),
  `paths.json` (each part's act id and its folder), `laws.csv`, `commits.csv`, `repo.json`.
- `tools/`: `tools/cfr.py` reads a section or a part on a given day by its citation ("12 CFR 1026.43");
  `tools/on.py` reads by act id or folder; the build, append and check scripts.

Until 2026-12-17 every part folder was at the top of the repository, named `title-<NN>-part-<NNNN>`
(`title-12-part-1026/`). That name is still each part's act id. The commit
`Layout: every part in title-<NN>/part-<NNNN>/ (data/paths.json)` moved them, file for file, with no change to any
text, and added `data/paths.json`, which maps every act id to its folder. Commits before it hold the old paths:
`git log --follow title-12/part-1026/sec-0043.md` follows a file across the move, and `tools/cfr.py` and
`tools/on.py` read either layout.

## Inside a part folder

- `README.md`: the part's sections, how often each changed and when.
- `sec-<number after the dot>.md`, every run of digits padded to four: 12 CFR 1026.43 is `sec-0043.md`, 17 CFR
  240.10b-5 is `title-17/part-0240/sec-0010b-0005.md`.
- `appendix-a.md`, `supplement-i.md` and the like: appendices and supplements.

Each file starts with the section's heading as printed, then one paragraph or table row per line.

## Top-level files

- `README.md`: what the repository holds, the commands, how versions are dated and credited.
- `REPRODUCE.md`: the sources and every part with its versions.
- `corpus.json`: describes the corpus for tools that read several Lexifina law repositories.
- `LICENSE`: the terms.

## Reading

    python tools/cfr.py 2022-06-01 "12 CFR 1026.43"
    python tools/cfr.py 2022-06-01 "12 CFR 1026"
    python tools/on.py 2022-06-01 title-12/part-1026 sec-0043
