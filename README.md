# Shikaku levels

Online puzzle list for the [Shikaku Android app](https://github.com/briacheu/game-shikaku). The app downloads `levels.json` when it has an internet connection, so new puzzles appear without installing a new APK.

## Rules for editing `levels.json`

- Never change or reuse an existing puzzle `id`: saved progress is stored by id.
- Increase `version` with every change; the app only uses a file with a higher version than the one it has.
- Only add puzzles made and checked by the tools in the app repo:
  ```bash
  python3 generator/levels.py add ../shihaku-levels/levels.json --tier 4 --count 12
  python3 generator/levels.py new-tier ../shihaku-levels/levels.json --name Grandmaster --sizes 10x16,10x17 --max-area 18
  python3 tests/test_puzzles.py ../shihaku-levels/levels.json
  ```

The app checks every downloaded file and ignores one that is broken, so a mistake here never breaks the app. Phones pick up a pushed change within about 5 minutes.
