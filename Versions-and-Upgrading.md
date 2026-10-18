There is no release yet. `.claude-plugin/plugin.json` says 0.1.0, no tag exists, and both install routes take main as it is. The first release will be a GitHub release with a zip of `skills/`, the README, LICENSE and SECURITY.md ([Development](Development#releases)); there is no package registry.

## Main since the first commit

All dates 2026, all on main.

| Commit | Date | What changed for users |
|---|---|---|
| 954d6aa | 10-17 | first commit: three skills, `hw.py`, the 85-source registry, the pack contract |
| ac75a80 | 10-18 | README banner; eval fixes; `tests/check_skills.py` skips the local eval output folder |
| dd0dd8e | 10-18 | eval results recorded; no change to the skills |
| 2fa5bd2 | 10-18 | `HW_RECORD` no longer writes key values into recorded fixtures |
| 29bc397 | 10-18 | `cal date` reads `709 AUC` and `1300 AH` (the year first), gives an AH year its own days and an EDTF interval, refuses Kalends, Nones and Ides and Islamic month names instead of misreading them, and lists ignored words in `notes`; the skill's date traps table says so |

## Upgrading

- Claude Code plugin: update the marketplace and the plugin from Claude Code's plugin menu.
- Plain skills: `git pull` in the clone; the linked folders follow.

The home folder (`~/.historywright`: config, cache, fetch log, pages, the DILA table) is kept across upgrades, and nothing in it changed format since the first commit.

## From 954d6aa to 29bc397

Only `cal date` and `cal span` answers can differ, and only for inputs that were misread before:

| Input | At 954d6aa | At 29bc397 |
|---|---|---|
| `709 AUC` | AD 709 | 45 BC |
| `1300 AH` | AD 1300 | AH 1300: 12 November 1882 to 1 November 1883 |
| `AH 1300` | the days of 1882 (1 January to 31 December) | 12 November 1882 to 1 November 1883, EDTF `1882-11-12/1883-11-01` |
| `1 Muharram 1 AH` | the year AD 1 | refused, with the form to use |
| `Ides of March 44 BC` | refused: "cannot read a year" | refused, with the day to give instead |
| `c. 100 BC` | 100 BC | 100 BC, with "ignored words: c." in `notes` |

The new behaviour is on [How dates are computed](How-Dates-Are-Computed#roman-and-islamic-years) and [Errors and edge cases](Errors-and-Edge-Cases#dates). The 954d6aa column comes from runs of that code on 2026-10-18, before the fix.

## Known doc errors

In the files at 29bc397, to be fixed with the first release:

1. The README, `plugin.json` and the `historywright-sources` skill say the registry holds "about 60 sources"; it holds 85 (`hw.py lint`).
2. The README's Caesar example presents a table of four lines as what `hw.py wd claims Q1048 --prop P569` prints; the command prints JSON ([Commands](Commands#wikidata)), and the four lines summarise it.
3. The hub's `references/cli.md` says every command prints one JSON object; argument errors print argparse's usage text and exit 2 ([Errors and edge cases](Errors-and-Edge-Cases#exit-codes)). It also leaves out `--limit`, `--lang`, `--max-age`, `--refetch`, `--name`, `--no-browser` and `keys --offline` ([Commands](Commands#all-commands-and-options)).
