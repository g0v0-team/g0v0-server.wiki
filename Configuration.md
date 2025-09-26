
## 数据库设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `MYSQL_HOST` | MySQL 服务器地址 | string | `localhost` |
| `MYSQL_PORT` | MySQL 服务器端口 | integer | `3306` |
| `MYSQL_DATABASE` | MySQL 数据库名称 | string | `osu_api` |
| `MYSQL_USER` | MySQL 用户名 | string | `osu_api` |
| `MYSQL_PASSWORD` | MySQL 密码 | string | `password` |
| `MYSQL_ROOT_PASSWORD` | MySQL root 密码 | string | `password` |
| `REDIS_URL` | Redis 连接 URL | string | `redis://127.0.0.1:6379/0` |

## JWT 设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `JWT_SECRET_KEY` | JWT 签名密钥 | string | `your_jwt_secret_here` |
| `JWT_ALGORITHM` | JWT 算法 | string | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | 访问令牌过期时间（分钟） | integer | `1440` |
| `JWT_AUDIENCE` | JWT 受众 | string | `5` |
| `JWT_ISSUER` | JWT 签发者 | string / null | `null` |

## OAuth 设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `OSU_CLIENT_ID` | OAuth 客户端 ID | integer | `5` |
| `OSU_CLIENT_SECRET` | OAuth 客户端密钥 | string | `FGc9GAtyHzeQDshWP5Ah7dega8hJACAJpQtw6OXk` |
| `OSU_WEB_CLIENT_ID` | Web OAuth 客户端 ID | integer | `6` |
| `OSU_WEB_CLIENT_SECRET` | Web OAuth 客户端密钥 | string | `your_osu_web_client_secret_here` |

## 服务器设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `HOST` | 服务器监听地址 | string | `0.0.0.0` |
| `PORT` | 服务器监听端口 | integer | `8000` |
| `DEBUG` | 是否启用调试模式 | boolean | `false` |
| `CORS_URLS` | 额外的 CORS 允许的域名列表 (JSON 格式) | array[string (url)] | `[]` |
| `SERVER_URL` | 服务器 URL | string (url) | `http://localhost:8000/` |
| `FRONTEND_URL` | 前端 URL，当访问从游戏打开的 URL 时会重定向到这个 URL，为空表示不重定向 | string (url) / null | `null` |
| `ENABLE_RATE_LIMIT` | 是否启用速率限制 | boolean | `true` |

## SignalR 服务器设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `SIGNALR_NEGOTIATE_TIMEOUT` | SignalR 协商超时时间（秒） | integer | `30` |
| `SIGNALR_PING_INTERVAL` | SignalR ping 间隔（秒） | integer | `15` |

## Fetcher 设置
Fetcher 用于从 osu! 官方 API 获取数据，使用 osu! 官方 API 的 OAuth 2.0 认证
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `FETCHER_CLIENT_ID` | Fetcher 客户端 ID | string | `""` |
| `FETCHER_CLIENT_SECRET` | Fetcher 客户端密钥 | string | `""` |
| `FETCHER_SCOPES` | Fetcher 权限范围，以逗号分隔每个权限 | array[string] | `["public"]` |

## 日志设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `LOG_LEVEL` | 日志级别 | string | `INFO` |

## 验证服务设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_TOTP_VERIFICATION` | 是否启用TOTP双因素验证 | boolean | `true` |
| `TOTP_ISSUER` | TOTP 认证器中的发行者名称 | string / null | `null` |
| `TOTP_SERVICE_NAME` | TOTP 认证器中显示的服务名称 | string | `g0v0! Lazer Server` |
| `TOTP_USE_USERNAME_IN_LABEL` | 在TOTP标签中使用用户名而不是邮箱 | boolean | `true` |
| `ENABLE_EMAIL_VERIFICATION` | 是否启用邮件验证功能 | boolean | `false` |
| `ENABLE_SMART_VERIFICATION` | 是否启用智能验证（基于客户端类型和设备信任） | boolean | `true` |
| `ENABLE_SESSION_VERIFICATION` | 是否启用会话验证中间件 | boolean | `true` |
| `ENABLE_MULTI_DEVICE_LOGIN` | 是否允许多设备同时登录 | boolean | `true` |
| `MAX_TOKENS_PER_CLIENT` | 每个用户每个客户端的最大令牌数量 | integer | `10` |
| `ENABLE_DEVICE_MANAGEMENT` | 是否启用设备管理功能 | boolean | `true` |
| `MAX_WEB_SESSIONS` | 网页端最大同时会话数 | integer | `5` |
| `MAX_CLIENT_SESSIONS` | 客户端最大同时会话数 | integer | `2` |
| `DEVICE_TRUST_DURATION_DAYS` | 设备信任持续天数 | integer | `30` |
| `LOCATION_TRUST_DURATION_DAYS` | 位置信任持续天数 | integer | `90` |
| `SMTP_SERVER` | SMTP 服务器地址 | string | `localhost` |
| `SMTP_PORT` | SMTP 服务器端口 | integer | `587` |
| `SMTP_USERNAME` | SMTP 用户名 | string | `""` |
| `SMTP_PASSWORD` | SMTP 密码 | string | `""` |
| `FROM_EMAIL` | 发件人邮箱 | string | `noreply@example.com` |
| `FROM_NAME` | 发件人名称 | string | `osu! server` |

## 监控设置
配置应用的监控选项，如 Sentry 和 New Relic。

将 newrelic.ini 配置文件放入项目根目录即可自动启用 New Relic 监控。如果配置文件不存在或 newrelic 包未安装，将跳过 New Relic 初始化。
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `SENTRY_DSN` | Sentry DSN，为空不启用 Sentry | string (url) / null | `null` |
| `NEW_RELIC_ENVIRONMENT` | New Relic 环境标识，设置为 "production" 或 "development" | string / null | `null` |

## GeoIP 配置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `MAXMIND_LICENSE_KEY` | MaxMind License Key（用于下载离线IP库） | string | `""` |
| `GEOIP_DEST_DIR` | GeoIP 数据库存储目录 | string | `./geoip` |
| `GEOIP_UPDATE_DAY` | GeoIP 每周更新的星期几（0=周一，6=周日） | integer | `1` |
| `GEOIP_UPDATE_HOUR` | GeoIP 每周更新时间（小时，0-23） | integer | `2` |

## 游戏设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_RX` (`ENABLE_RX`, `ENABLE_OSU_RX`) | 启用 RX mod 统计数据 | boolean | `false` |
| `ENABLE_AP` (`ENABLE_AP`, `ENABLE_OSU_AP`) | 启用 AP mod 统计数据 | boolean | `false` |
| `ENABLE_ALL_MODS_PP` | 启用所有 Mod 的 PP 计算 | boolean | `false` |
| `ENABLE_SUPPORTER_FOR_ALL_USERS` | 启用所有新注册用户的支持者状态 | boolean | `false` |
| `ENABLE_ALL_BEATMAP_LEADERBOARD` | 启用所有谱面的排行榜 | boolean | `false` |
| `ENABLE_ALL_BEATMAP_PP` | 允许任何谱面获得 PP | boolean | `false` |
| `SEASONAL_BACKGROUNDS` | 季节背景图 URL 列表 | array[string] | `[]` |
| `BEATMAP_TAG_TOP_COUNT` | 显示在结算列表的标签所需的最低票数 | integer | `2` |

## 缓存设置

### 谱面缓存
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_BEATMAP_PRELOAD` | 启用谱面缓存预加载 | boolean | `true` |
| `BEATMAP_CACHE_EXPIRE_HOURS` | 谱面缓存过期时间（小时） | integer | `24` |

### 排行榜缓存
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_RANKING_CACHE` | 启用排行榜缓存 | boolean | `true` |
| `RANKING_CACHE_EXPIRE_MINUTES` | 排行榜缓存过期时间（分钟） | integer | `10` |
| `RANKING_CACHE_REFRESH_INTERVAL_MINUTES` | 排行榜缓存刷新间隔（分钟） | integer | `10` |
| `RANKING_CACHE_MAX_PAGES` | 最多缓存的页数 | integer | `20` |
| `RANKING_CACHE_TOP_COUNTRIES` | 缓存前N个国家的排行榜 | integer | `20` |

### 用户缓存
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_USER_CACHE_PRELOAD` | 启用用户缓存预加载 | boolean | `true` |
| `USER_CACHE_EXPIRE_SECONDS` | 用户信息缓存过期时间（秒） | integer | `300` |
| `USER_SCORES_CACHE_EXPIRE_SECONDS` | 用户成绩缓存过期时间（秒） | integer | `60` |
| `USER_BEATMAPSETS_CACHE_EXPIRE_SECONDS` | 用户谱面集缓存过期时间（秒） | integer | `600` |
| `USER_CACHE_MAX_PRELOAD_USERS` | 最多预加载的用户数量 | integer | `200` |
| `USER_CACHE_CONCURRENT_LIMIT` | 并发缓存用户的限制 | integer | `10` |

## 资源代理设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `ENABLE_ASSET_PROXY` | 启用资源代理 | boolean | `false` |
| `CUSTOM_ASSET_DOMAIN` | 自定义资源域名 | string | `g0v0.top` |
| `ASSET_PROXY_PREFIX` | assets.ppy.sh 的自定义前缀 | string | `assets-ppy` |
| `AVATAR_PROXY_PREFIX` | a.ppy.sh 的自定义前缀 | string | `a-ppy` |
| `BEATMAP_PROXY_PREFIX` | b.ppy.sh 的自定义前缀 | string | `b-ppy` |

## 反作弊设置
| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `SUSPICIOUS_SCORE_CHECK` | 启用可疑分数检查（star>25&acc<80 或 pp>3000） | boolean | `true` |
| `BANNED_NAME` | 禁止使用的用户名列表 | array[string] | `["mrekk", "vaxei", "btmc", "cookiezi", "peppy", "saragi", "chocomint"]` |

## 存储服务设置
用于存储回放文件、头像等静态资源。

### 本地存储 (推荐用于开发环境)

本地存储将文件保存在服务器的本地文件系统中，适合开发和小规模部署。

```bash
STORAGE_SERVICE="local"
STORAGE_SETTINGS='{"local_storage_path": "./storage"}'
```

### Cloudflare R2 存储 (推荐用于生产环境)

```bash
STORAGE_SERVICE="r2"
STORAGE_SETTINGS='{
  "r2_account_id": "your_cloudflare_account_id",
  "r2_access_key_id": "your_r2_access_key_id",
  "r2_secret_access_key": "your_r2_secret_access_key",
  "r2_bucket_name": "your_bucket_name",
  "r2_public_url_base": "https://your-custom-domain.com"
}'
```

### AWS S3 存储

```bash
STORAGE_SERVICE="s3"
STORAGE_SETTINGS='{
  "s3_access_key_id": "your_aws_access_key_id",
  "s3_secret_access_key": "your_aws_secret_access_key",
  "s3_bucket_name": "your_s3_bucket_name",
  "s3_region_name": "us-east-1",
  "s3_public_url_base": "https://your-custom-domain.com"
}'
```

| 变量名 | 描述 | 类型 | 默认值 |
|------|------|--------|------|
| `STORAGE_SERVICE` | 存储服务类型：local、r2、s3 | enum(local, r2, s3) | `local` |
| `STORAGE_SETTINGS` | 存储服务配置 (JSON 格式) | LocalStorageSettings / CloudflareR2Settings / AWSS3StorageSettings | `{"local_storage_path":"./storage"}` |

## 旁观服务器设置
| 变量名 | 描述 | 类型 | 默认值 |
|--------|------|--------|--------|
| `SAVE_REPLAYS` | 是否保存回放，设置为 `1` 为启用 | boolean | `0` |
| `REDIS_HOST` | Redis 服务器地址 | string | `localhost` |
| `SHARED_INTEROP_DOMAIN` | API 服务器（即本服务）地址 | string (url) | `http://localhost:8000` |
| `SERVER_PORT` | 旁观服务器端口 | integer | `8006` |
| `SP_SENTRY_DSN` | 旁观服务器的 Sentry DSN | string | `null` |


> 上次生成：2025-09-26 12:40:15 UTC于提交 [`99d3f972f374e11b610a11ff5b7a21aa220ec0e0`](https://github.com/GooGuTeam/g0v0-server/commit/99d3f972f374e11b610a11ff5b7a21aa220ec0e0)

> **注意: 在生产环境中，请务必更改默认的密钥和密码！**
