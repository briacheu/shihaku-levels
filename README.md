# Puzzle Box levels

Online puzzle lists for the [Puzzle Box Android app](https://github.com/briacheu/game-shikaku). The app downloads these files when it has an internet connection, so new puzzles appear without installing a new APK.

| File | Game |
|---|---|
| `levels.json` | Shikaku |
| `bridges.json` | Bridges |
| `cryptic.json` | Cryptic |
| `connect.json` | Connect |
| `sudoku.json` | Sudoku |
| `merge.json` | Merge |

## Rules for editing

- Never change or reuse an existing puzzle `id`: saved progress is stored by id.
- Increase `version` with every change; the app only uses a file with a higher version than the one it has.
- Only add puzzles made and checked by the tools in the app repo (the game is picked from the file name):
  ```bash
  # Shikaku
  python3 generator/levels.py add ../shihaku-levels/levels.json --tier 4 --count 12
  python3 generator/levels.py new-tier ../shihaku-levels/levels.json --name Grandmaster --sizes 10x16,10x17 --max-area 18
  python3 tests/test_puzzles.py ../shihaku-levels/levels.json

  # Bridges
  python3 generator/levels.py add ../shihaku-levels/bridges.json --tier 4 --count 12
  python3 generator/levels.py new-tier ../shihaku-levels/bridges.json --name Grandmaster --sizes 10x14,10x15 --islands 35-42
  python3 tests/test_bridges.py ../shihaku-levels/bridges.json

  # Connect
  python3 generator/levels.py add ../shihaku-levels/connect.json --tier 4 --count 12
  python3 generator/levels.py new-tier ../shihaku-levels/connect.json --name Grandmaster --sizes 11x11 --pairs 10-13
  python3 tests/test_connect.py ../shihaku-levels/connect.json

  # Sudoku (tiers 1-6: Beginner .. Master)
  python3 generator/generate_sudoku.py --add ../shihaku-levels/sudoku.json --tier 4 --count 12
  python3 tests/test_sudoku.py ../shihaku-levels/sudoku.json

  # Merge (tiers 1-7: each tier has a fixed board size and goal tile)
  node generator/generate_merge.mjs --add ../shihaku-levels/merge.json --tier 7 --count 6
  node generator/generate_merge.mjs --check ../shihaku-levels/merge.json

  # Cryptic: write new clues at the end of generator/cryptic_bank.py, then
  python3 generator/generate_cryptic.py --update ../shihaku-levels/cryptic.json --minis 1
  python3 tests/test_cryptic.py ../shihaku-levels/cryptic.json
  ```

The app checks every downloaded file and ignores one that is broken, so a mistake here never breaks the app. Phones pick up a pushed change within about 5 minutes.
