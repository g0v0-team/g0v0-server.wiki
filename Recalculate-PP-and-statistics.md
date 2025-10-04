Use `tools/recalculate.py`

```
usage: recalculate.py [-h] [--user-id USER_IDS] [--mode MODES] [--mod MODS] [--beatmap-id BEATMAP_IDS] [--beatmapset-id BEATMAPSET_IDS] [--dry-run] [--concurrency CONCURRENCY] [--all]

Recalculate stored performance data

options:
  -h, --help            show this help message and exit
  --user-id USER_IDS    Filter by user id
  --mode MODES          Filter by game mode (accepts names like osu, taiko or numeric ids)
  --mod MODS            Filter by mod acronym (can be passed multiple times or comma separated)
  --beatmap-id BEATMAP_IDS
                        Filter by beatmap id
  --beatmapset-id BEATMAPSET_IDS
                        Filter by beatmapset id
  --dry-run             Execute without committing changes
  --concurrency CONCURRENCY
                        Maximum number of concurrent recalculation tasks
  --all                 Recalculate all users across all modes (ignores filter requirement)
```