# Project rules for Claude

## What this is

ParkingLotDataCollection is a Python 3 project that pulls parking lot data from several German city
APIs and unifies it into one JSON file. There is no package and no build step. `README.md` documents
the unified data format.

- `ParkingLotDataCollection.py`: the entry point. It calls `loadData` of each city module, in order
  Bonn, Frankfurt, Cologne, Munich, concatenates the results and writes them to
  `savedData/<timestamp>.json`.
- `Bonn.py`, `Cologne.py`, `Frankfurt.py`, `Munich.py`: one module per city, each maps the raw city
  format to the unified record. The static lookup tables (latitude, prices, streets) per lot are hard
  coded in these files.
- `loading/` holds the raw staged data per city, it is overwritten on each run. `savedData/` holds
  the unified output.
- `requirements.txt` pins `requests`.

## Running it

```bash
pip install -r requirements.txt
python ParkingLotDataCollection.py
```

## Known quirks

- **The city endpoints are third party and may be gone.** These are public municipal URLs that were
  valid when the script was written, a failing fetch is expected over time and is not a code bug.
- **The unified records are built by string concatenation**, not by serialising a dict. Keep the
  exact key order and the `"Unknown"` fallbacks when you touch a city module, the readme documents
  that shape.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.3`, `1.0.2`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
