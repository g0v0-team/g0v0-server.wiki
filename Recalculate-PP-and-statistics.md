Use `tools/recalculate.py`

```
usage: recalculate.py [-h] [--dry-run] [--concurrency CONCURRENCY] [--output-csv OUTPUT_CSV] [--max-cached-beatmaps-count MAX_CACHED_BEATMAPS_COUNT]
                      [--additional-count ADDITIONAL_COUNT]
                      {performance,leaderboard,rating,all} ...

Recalculate stored performance data

positional arguments:
  {performance,leaderboard,rating,all}
                        Available commands
    performance         Recalculate performance points (pp) and best scores
    leaderboard         Recalculate leaderboard (TotalScoreBestScore)
    rating              Recalculate beatmap difficulty ratings
    all                 Execute performance, leaderboard, and rating with --all

options:
  -h, --help            show this help message and exit
  --dry-run             Execute without committing changes
  --concurrency CONCURRENCY
                        Maximum number of concurrent recalculation tasks
  --output-csv OUTPUT_CSV
                        Output results to a CSV file at the specified path
  --max-cached-beatmaps-count MAX_CACHED_BEATMAPS_COUNT
                        Maximum number of beatmaps to cache (<=0 means no limit)
  --additional-count ADDITIONAL_COUNT
                        Number of additional beatmaps before cleanup (<=0 means cleanup immediately)
```

## Recalculate performance point

You can use subcommand `performance` to recalculate performance point with some filters. See filters by `-h` option.

## Recalculate leaderboard & statistics

If you change the settings about ranked maps or statistics, you can use subcommand `leaderboard` to recalculate. Filters are also viewed by `-h` option.

## Recalculate star ratings

If you changed the calculator, you maybe need to recalculate all star ratings of beatmap. Subcommand `rating` is a good idea. Filters are also viewed by `-h` option.

## Recalculate all

We provide a shoutcut `all` subcommand to recalculate ratings, performances and leaderboards. The order is rating -> performance -> leaderboard.