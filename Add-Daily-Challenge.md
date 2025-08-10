在 redis 输入以下

```redis
HSET daily_challenge:%Y-%m-%d beatmap <谱面id>
HSET daily_challenge:%Y-%m-%d ruleset_id <游戏模式>
HSET daily_challenge:%Y-%m-%d required_mods [额外mod，可选]
```

其中 `%Y-%m-%d` 为每日挑战应用的日期。 e.g. `2025-08-10`

等待 UTC 0 点后或者重启服务器，服务器会自动应用每日挑战。
