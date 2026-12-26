# CardinalDL CLI reference

This is the complete reference for the CardinalDL command-line interface. Use the [Index](#index) to jump to a specific argument.

The CLI shares the same account and settings as the CardinalDL GUI (it reads the same `storage.db`).  
Anything you do not pass on the command line falls back to what the GUI has configured, and only then to a built-in default.  
See [How defaults work](#how-defaults-work) for the full picture.

```
cardinaldl [options]
```

> [!IMPORTANT]
> You must be signed in before the CLI can download or list anything. Sign in from the GUI, or use [`--login`](#login) once from the command line.  
> `--service` is required for every mode except [`--login`](#login), [`--listlangs`](#listlangs), [`--self-update`](#self-update), and [`--sync-download`](#sync-download).

---

## Modes at a glance

The CLI does one thing per run, decided by which arguments you pass:

| Mode | Trigger | Example |
| :-- | :-- | :-- |
| Download | [`--item`](#item) (plus [`--episode`](#episode) for a series) | `cardinaldl --service crunchy -i ABC -s 1 -e 5` |
| Download an episode by ID | [`--episode`](#episode) with a bare episode ID (no `--item`) | `cardinaldl --service crunchy -e EPISODE_ID` |
| Download a season by ID | [`--season`](#season) + [`--episode`](#episode) with a season ID (no `--item`) | `cardinaldl --service crunchy -s SEASON_ID -e 1-5` |
| List an item | [`--listitem`](#listitem) (`--srz`) | `cardinaldl --service crunchy --srz ABC` |
| List a season by ID | [`--season`](#season) with a season ID (no `--listitem`, no `--episode`) | `cardinaldl --service crunchy -s SEASON_ID` |
| List an episode by ID | [`--listitem`](#listitem) (`--srz`) with an episode ID | `cardinaldl --service crunchy --srz EPISODE_ID` |
| Search a service | [`--search`](#search) | `cardinaldl --service crunchy --search "cowboy bebop"` |
| Sign in | [`--login`](#login) | `cardinaldl --login --email you@example.com --password pw` |
| List languages | [`--listlangs`](#listlangs) | `cardinaldl --listlangs` |
| Restore settings backup | [`--sync-download`](#sync-download) + [`--sync-key`](#sync-key) | `cardinaldl --sync-download --sync-key 'your-key'` |
| Update the CLI | [`--self-update`](#self-update) | `cardinaldl --self-update` |

Downloading/listing an episode or season by its bare ID works only on services that can resolve that ID without the parent series. When a service can't, the CLI says so and points you to the `--item` / `--srz` form.

---

## Index

- [Global & required](#global--required)
    - [`--service`](#service)
    - [`--configpath`](#configpath)
    - [`--lang`](#lang)
- [Network](#network)
    - [`--proxy`](#proxy)
    - [`--auth-proxy`](#auth-proxy)
- [Selecting what to download](#selecting-what-to-download)
    - [`--item`, `-i`](#item)
    - [`--season`, `-s`](#season)
    - [`--episode`, `-e`](#episode)
- [Video](#video)
    - [`--videoquality`, `--vq`](#videoquality)
    - [`--hybrid`](#hybrid)
    - [`--fallback`](#fallback)
    - [`--novideo`](#novideo)
- [Audio](#audio)
    - [`--audioquality`, `--aq`](#audioquality)
    - [`--dublang`, `--dl`](#dublang)
    - [`--noaudio`](#noaudio)
- [Subtitles](#subtitles)
    - [`--dlsubs`, `--ds`](#dlsubs)
    - [`--forcesubformat`](#forcesubformat)
    - [`--nosubs`](#nosubs)
- [Output & muxing](#output--muxing)
    - [`--outputformat`](#outputformat)
    - [`--filename`, `--fn`](#filename)
    - [`--skipvidmux`](#skipvidmux)
    - [`--skipaudiomux`](#skipaudiomux)
    - [`--skipsubmux`](#skipsubmux)
- [Paths](#paths)
    - [`--dlpath`, `--dlp`](#dlpath)
    - [`--temppath`, `--tp`](#temppath)
- [Download history](#download-history)
    - [`--save-to-history`](#save-to-history)
- [Listing & info](#listing--info)
    - [`--listitem`, `--srz`](#listitem)
    - [`--full`](#full)
    - [`--workers`, `-w`](#workers)
    - [`--jsonoutput`, `--jo`](#jsonoutput)
    - [`--search`](#search)
    - [`--listlangs`](#listlangs)
- [Authentication](#authentication)
    - [`--login`](#login)
    - [`--email`](#email)
    - [`--password`](#password)
- [Settings sync](#settings-sync)
    - [`--sync-download`](#sync-download)
    - [`--sync-key`](#sync-key)
    - [`--sync-outputpath`](#sync-outputpath)
- [Maintenance](#maintenance)
    - [`--self-update`](#self-update)
- [Built-ins](#built-ins)
    - [`--help`, `-h`](#help)
    - [`--version`, `-V`](#version)
- [Example commands](#example-commands)
- [How defaults work](#how-defaults-work)

---

## Global & required

#### <a id="service"></a>`--service`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | choice | `adn`, `akiba`, `amazon`, `animebox`, `appletv`, `crunchy`, `disney`, `hbomax`, `hidive`, `jonuplay`, `joyn`, `justwatch`, `ma`, `mgm`, `netflix`, `oceanveil`, `paramount`, `peacock`, `playerpl`, `rtl`, `shudder`, `skyshowtime`, `toggo`, `viki` | none (required) |

The service to use, by short name. The value is lower-cased, so `CRUNCHY` and `crunchy` are the same.  
Required for every mode except [`--login`](#login), [`--listlangs`](#listlangs), [`--self-update`](#self-update), and [`--sync-download`](#sync-download). Omitting it where it is required exits with `Missing required argument: service`.  
If the service exists but is not in your account's allowed services, the run exits after login with a "not available for this account" message.  
Only video services work on the CLI. Music services are available in the GUI and the Docker web UI.  
Run [`--help`](#help) to see the exact list your build supports.

#### <a id="configpath"></a>`--configpath`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--cp`, `--configPath` | string | n/a | platform default storage location |

Path to a `storage.db` to use instead of the default.  

#### <a id="lang"></a>`--lang`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | string | n/a | `CARDINALDL_LANGUAGE`, else your system language |

Language for the CLI's own help and messages, for example `de` or `en`. This does not change which dubs or subtitles are downloaded. Use [`--dublang`](#dublang) and [`--dlsubs`](#dlsubs) for that.  
Set the `CARDINALDL_LANGUAGE` environment variable to choose a language for every run. `--lang` wins over it.  
Translations are downloaded when needed and cached. Anything without a translation is shown in English.  
Labels in listing output are translated too. If a script reads that output, use [`--jsonoutput`](#jsonoutput) or pass `--lang en`.

---

## Network

Without these flags the CLI uses the proxies set in the GUI, either globally (Settings > Application > Network) or for one service (Settings > Service defaults). The flags only affect the current run and do not change your saved settings.

Both flags take one proxy URL, or `off`. Supported schemes are `http`, `https`, `socks`, `socks4`, `socks4a`, `socks5`, and `socks5h`. An address without a scheme uses HTTP. With `socks5` DNS lookups happen on your machine, and with `socks5h` they go through the proxy. Put a login in the URL, like `socks5h://user:pass@127.0.0.1:1080`.

They only apply to commands that talk to a service. Combining them with [`--login`](#login), [`--listlangs`](#listlangs), [`--self-update`](#self-update), or [`--sync-download`](#sync-download) is an error.

#### <a id="proxy"></a>`--proxy`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | string (proxy URL or `off`) | n/a | GUI Complete proxy |

Send all requests and downloads for the service through this proxy. It takes priority over [`--auth-proxy`](#auth-proxy).  
`--proxy off` ignores every proxy saved in the GUI for this run, including the Auth proxy. Add [`--auth-proxy`](#auth-proxy) if you still want one for sign-in requests.

#### <a id="auth-proxy"></a>`--auth-proxy`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--authProxy` | string (proxy URL or `off`) | n/a | GUI Auth proxy |

Send only the service's login and token refresh requests through this proxy. Downloads do not use it.  
If a Complete proxy is saved in the GUI, that one still wins. Pass `--proxy off` along with `--auth-proxy` to use only the Auth proxy.

---

## Selecting what to download

#### <a id="item"></a>`--item`, `-i`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-i` | string | n/a | none |

The item (title) ID to download. Passing this puts the CLI in download mode. If the item is a movie, it downloads straight away.  
Passing [`--season`](#season) or [`--episode`](#episode) for a movie is an error. If the item is a series, you must also pass [`--episode`](#episode).  
You can also download without `--item` by passing a bare episode ID to [`--episode`](#episode), or a season ID to [`--season`](#season) together with [`--episode`](#episode). See those options.

#### <a id="season"></a>`--season`, `-s`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-s` | string or number | n/a | `1` (when downloading a series) |

Season number or season ID. When downloading a series and this is omitted, it defaults to season `1`.  
If two seasons share the same number, pass the season ID instead.  
Passed on its own with a season ID (without [`--listitem`](#listitem)), it lists a season directly by its ID, for services that support that.  
Passed with a season ID **and** [`--episode`](#episode) but no [`--item`](#item), it downloads the selected episodes of that season directly by its ID, for services that support that.

#### <a id="episode"></a>`--episode`, `-e`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-e` | string | n/a | none (required to download a series episode) |

Which episode(s) to download. Accepts a single number (`5`), an episode ID, a range (`01-24`), a comma list (`1,3,5`), or a mix (`1-3,7`).  
Episodes named in a range that do not exist are skipped with a warning rather than failing the whole run. Ignored for movies.  
Passed on its own with an episode ID (no [`--item`](#item) and no [`--season`](#season)), it downloads that single episode directly by its ID, for services that support that. With no season context a bare `-e` must be one episode ID. Numbers, ranges, and lists need a [`--season`](#season) or [`--item`](#item) to resolve against.

---

## Video

#### <a id="videoquality"></a>`--videoquality`, `--vq`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--vq`, `--videoQuality` | string (`resolution@codec@range`) | n/a | Video & audio page |

Video quality as `resolution@codec@range`. Examples: `1080p`, `2160p@hevc@dv`, `1080p@@dv` (empty codec slot).  
Use `highest` as the resolution to take the best available. Any slot you leave empty follows the Video & audio page. Resolutions snap to the nearest known tier.  
A specific resolution you type is treated as an exact requirement and fails if it is missing, unless you also pass [`--fallback`](#fallback).

#### <a id="hybrid"></a>`--hybrid`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | Video & audio page (`createHybridByDefault`) |

Generate a hybrid video track when the service supports it.

#### <a id="fallback"></a>`--fallback`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

When a requested quality cannot be met, fall through the Video & audio page priorities and take the next-best track instead of failing.  
Applies to both video and audio selection. When a fallback happens, the CLI prints what it had to give up (resolution, codec, or range).

#### <a id="novideo"></a>`--novideo`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Do not download the video track.  
Combining `--novideo`, [`--noaudio`](#noaudio), and [`--nosubs`](#nosubs) all at once is an error, since it leaves nothing to download.

---

## Audio

#### <a id="audioquality"></a>`--audioquality`, `--aq`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--aq`, `--audioQuality` | string (`LANG:format@channels@kbps`) | n/a | Video & audio page |

Per-language audio quality as `LANG:format@channels@kbps`. Examples: `EN:atmos,FR:eac3@5.1` or `EN:@5.1` (empty format slot).  
Comma-separate to list more than one language. Any slot you leave empty follows the Video & audio page.  
A language named here is added to the dubs to download even if it is not in [`--dublang`](#dublang).

#### <a id="dublang"></a>`--dublang`, `--dl`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--dl`, `--dubLang` | string list | n/a | GUI stored dubs (`defaultDubs`) |

Dub language(s) to download. Accepts a comma list (`JP,EN`) or a JSON array (`["JP","EN"]`). Use `all` to take every available dub.  
Codes you type here are strict: if a title does not have one, that episode fails.  
Codes that come from the GUI defaults are treated as a preference: a missing one is skipped with a warning and the rest still download.  
Cleared by [`--noaudio`](#noaudio). Unknown codes are rejected before any download starts. Run [`--listlangs`](#listlangs) to see valid codes.

#### <a id="noaudio"></a>`--noaudio`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Do not download any audio track. This clears [`--dublang`](#dublang) for the run.

---

## Subtitles

#### <a id="dlsubs"></a>`--dlsubs`, `--ds`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--ds` | string list | n/a | GUI stored subs (`defaultSubs`) |

Subtitle language(s) to download, same code format as [`--dublang`](#dublang). Use `all` to take every (non-forced) subtitle.  
Add a variant tag per language to pick a specific track:

- `:full` for the full subtitle track
- `:cc`, `:sdh`, `:caption` for the SDH/CC track
- `:both` for both variants

A bare code (for example `EN`) follows the GUI SDH/CC setting. Example: `--dlsubs EN:cc,DE:full`.  
An unknown variant tag stops the run with a message listing the valid tags.

#### <a id="forcesubformat"></a>`--forcesubformat`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--forceSubFormat` | choice | `srt`, `ass`, `vtt`, `auto`, `raw`, `original` | GUI setting, else `raw` |

Force subtitles into a specific output format. When not set, the CLI uses the GUI's stored subtitle format if it is one of these, otherwise `raw`.

#### <a id="nosubs"></a>`--nosubs`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Do not download any subtitles.

---

## Output & muxing

#### <a id="outputformat"></a>`--outputformat`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--outputFormat` | choice | `mkv`, `mp4` | GUI setting, else `mkv` |

Container to write the finished file into. When not set, the CLI uses the GUI's stored output format if it is one of these, otherwise `mkv`.  
With `mp4`, subtitles are saved as separate files next to the video instead of being muxed in. The exception is 3D video, where they are muxed.

#### <a id="filename"></a>`--filename`, `--fn`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--fn`, `--fileName` | string | n/a | service default naming |

Output filename. When not set, the service's default naming is used. That is the per-service episode or movie filename template from the service's own settings page if you set one, otherwise the global template on the Files & folders page (Settings > Downloads > Files & folders).

The value is a template: any `{placeholder}` in it is replaced with the matching value, and the rest is kept as you typed it. A value with **no** braces is used literally as the filename. Don't add an extension, the container from [`--outputformat`](#outputformat) adds it. In a template, illegal filename characters are stripped and any placeholder that has no value, or that is misspelled, is dropped and the leftover separators are tidied up.

The same placeholders work here, on the GUI's Files & folders page, and in each service's own template. They fall into three groups.

**Content** - known before the download starts:

| Placeholder | Replaced with |
| :-- | :-- |
| `{seriesName}` | Series title |
| `{seriesNameDots}` | Series title with dots instead of spaces |
| `{movieName}` | Movie title |
| `{movieNameDots}` | Movie title with dots instead of spaces |
| `{episodeName}` | Episode title |
| `{episodeNameDots}` | Episode title with dots instead of spaces |
| `{year}` | Release year |
| `{seasonNumber}` | Season number |
| `{seasonNumberDD}` | Two-digit season number, e.g. `01` |
| `{episodeNumber}` | Episode number |
| `{episodeNumberDD}` | Two-digit episode number, e.g. `05`, or `05.5` for episode 5.5 |
| `{episodeID}` | Service episode ID |

**MediaInfo** - read from the finished file, so they reflect what was actually downloaded:

| Placeholder | Replaced with |
| :-- | :-- |
| `{quality}` | Detected resolution, e.g. `1080p` |
| `{width}` | Detected video width |
| `{height}` | Detected video height |
| `{videoCodec}` | Detected video codec, e.g. `H264` or `H265` |
| `{videoCodecX}` | Detected video codec in x264/x265 style |
| `{bitDepth}` | Detected bit depth, e.g. `10bit` |
| `{audioCodec}` | Detected primary audio codec, e.g. `AAC` or `EAC3` |
| `{audioAtmos}` | `Atmos` if the primary audio track has Atmos, empty otherwise |
| `{audioChannels}` | Detected channel layout, e.g. `2.0` or `5.1` |
| `{dynamicRange}` | Detected HDR format, e.g. `HDR10` or `DV` |

**Languages & source**:

| Placeholder | Replaced with |
| :-- | :-- |
| `{audioLanguage}` | Primary audio language name |
| `{audioLanguageCode}` | Primary audio language code |
| `{audioLanguages}` | All audio language names |
| `{audioLanguageCodes}` | All audio language codes |
| `{audioLanguageShort}` | Primary short language tag, e.g. `Ger` or `Jap` |
| `{audioLanguagesShort}` | All short audio language tags |
| `{subtitleLanguage}` | Primary subtitle language name |
| `{subtitleLanguageCode}` | Primary subtitle language code |
| `{subtitleLanguages}` | All subtitle language names |
| `{subtitleLanguageCodes}` | All subtitle language codes |
| `{subtitleLanguageShort}` | Primary short subtitle language tag, e.g. `Ger` |
| `{subtitleLanguagesShort}` | All short subtitle language tags, e.g. `Ger.Eng` |
| `{subtitleRelease}` | All short subtitle tags plus `Sub`, e.g. `Ger.Eng.Sub` |
| `{dualAudio}` | Audio mode: empty for one track, `DL` for two, `ML` for more |
| `{service}` | Full service name |
| `{source}` | Short source tag, e.g. `CR` or `AMZN` |
| `{sourceType}` | Source type, always `WEB` |
| `{autoGerSubDub}` | Legacy `GerDub`/`GerSub` value |

Because the MediaInfo and language placeholders are filled from the finished file, a template that uses them is only resolved after the download completes.

#### <a id="skipvidmux"></a>`--skipvidmux`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Keep the video as its own file instead of muxing it into the output container.

#### <a id="skipaudiomux"></a>`--skipaudiomux`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Keep every audio track as its own file instead of muxing them in.

#### <a id="skipsubmux"></a>`--skipsubmux`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Keep every subtitle track as its own file instead of muxing them in. The files are named with the unmuxed subtitle template from the GUI (Settings > Downloads > Subtitles).

---

## Paths

#### <a id="dlpath"></a>`--dlpath`, `--dlp`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--dlp` | string | n/a | GUI download path, else current folder |

Where to write the finished file. When downloading, the path must already exist or the run exits. This applies with [`--item`](#item), a bare [`--episode`](#episode) ID, or a [`--season`](#season) ID plus [`--episode`](#episode).  
When not set, the CLI uses the output folder from your GUI settings for this service and media type. The global ones live on the Files & folders page (Settings > Downloads > Files & folders) under Output folders, as separate Movies and Series folders, and each service can override them on its own settings page. If none is set it uses your general download path.  
A stored Windows path on a non-Windows machine is ignored with a warning and the current folder is used instead.  
The CLI always writes the file directly into this path. It does not build a per-series/season subfolder the way the GUI does.

#### <a id="temppath"></a>`--temppath`, `--tp`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--tp`, `--tempPath` | string | n/a | configured temp folder |

Override the temp folder used for in-progress segments before the final file is assembled.

---

## Download history

#### <a id="save-to-history"></a>`--save-to-history`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--saveToHistory` | boolean | n/a | `false` |

Record each successfully downloaded item to the completed-downloads history, the same history the GUI and the Docker web UI show.  
By default a CLI download finishes without touching that list, so nothing you download from the command line appears there unless you pass this flag. Each item is added as it completes, and it merges into the stored history rather than replacing it.  
Has no effect in listing, search, or other non-download modes.

---

## Listing & info

#### <a id="listitem"></a>`--listitem`, `--srz`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--srz` | string | n/a | none |

Output the series/season/episode information for an item and exit without downloading. For a series it lists seasons and episodes. For a movie it prints the movie's details.  
The ID may be a series, a movie, or (on services that support it) a bare episode ID, in which case it prints that one episode's details.  
Pass [`--season`](#season) to focus on one season. Output goes to stdout as formatted text unless [`--jsonoutput`](#jsonoutput) is set.

#### <a id="full"></a>`--full`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Include richer per-track detail (available audio tracks, subtitle variants, and qualities) in listing output. This covers both [`--listitem`](#listitem) and the by-ID season listing ([`--season`](#season) with a season ID).  
This loads manifests, so it takes longer to return. Use [`--workers`](#workers) to speed it up.

#### <a id="workers"></a>`--workers`, `-w`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-w` | number | n/a | `1` |

Maximum parallel workers for [`--full`](#full) listings. Only used with `--full`. An invalid value falls back to `1` with a warning.

#### <a id="jsonoutput"></a>`--jsonoutput`, `--jo`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--jo`, `--jsonOutput` | string (file path) | n/a | none (stdout) |

Write listing or search data as JSON to the given file path instead of printing to stdout. Affects [`--listitem`](#listitem), season listings, and [`--search`](#search).

#### <a id="search"></a>`--search`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | string (query) | n/a | none |

Search a service for a title and list the matches, then exit without downloading. Requires [`--service`](#service), and you must be signed in to that service in the GUI first. An empty query is rejected.  
Each match prints as `[ID] Title`, with any extra details indented under it. The `ID` is the item ID you then pass to [`--item`](#item) or [`--listitem`](#listitem). When nothing matches, it prints `No results found`.  
Pass [`--jsonoutput`](#jsonoutput) to write the results to a file as JSON instead of printing them. The JSON is `{ "service", "query", "results": [...] }`, where each result has `title`, `urlInput` (the ID), an optional `image`, and optional `custom_data`.  
`--search` cannot be combined with [`--item`](#item), [`--listitem`](#listitem), [`--season`](#season), [`--episode`](#episode), [`--login`](#login), [`--listlangs`](#listlangs), [`--self-update`](#self-update), or [`--sync-download`](#sync-download).

#### <a id="listlangs"></a>`--listlangs`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Print every language code with its display name and aliases, then exit.  
Works without a service and without being signed in, since it only reads the built-in language table.

---

## Authentication

#### <a id="login"></a>`--login`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | boolean | n/a | `false` |

Sign in to your CardinalDL account from the command line. Requires both [`--email`](#email) and [`--password`](#password).  
This clears any stored account and device keys first, then signs in fresh. `--service` is not required in this mode.

#### <a id="email"></a>`--email`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | string | n/a | none |

Account email address, used only with [`--login`](#login). It must be a valid email address. The CLI rejects anything that isn't before trying to sign in.  
Older accounts signed in with a username. Those now log in by email, and existing username accounts can be migrated at <https://cardinaldl.com/portal/login?migrate=1>.

#### <a id="password"></a>`--password`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| none | string | n/a | none |

Account password, used only with [`--login`](#login).

---

## Settings sync

Settings sync keeps a client-side-encrypted copy of your settings and service logins on the CardinalDL server. You set it up in the desktop app under "My Account > Settings sync", with a key of at least 8 characters. The server never sees your key or your data, and a lost key means the backup can't be recovered. On the CLI, [`--sync-download`](#sync-download) is the restore side. Creating a backup is done in the GUI.

#### <a id="sync-download"></a>`--sync-download`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--syncDownload` | boolean | n/a | `false` |

Download your encrypted settings backup, replace this install's `storage.db`, and exit. Requires [`--sync-key`](#sync-key), and you must be signed in first ([`--login`](#login)). On a normal restore your old database is kept as `storage.db.old-N` and this device's login is carried over so you stay signed in. Your download queue, history, schedules, and temp folder also belong to the device. They are not part of the backup, and the ones already on this install are kept. It replaces the `storage.db` at the default location, or the one next to [`--configpath`](#configpath). Use [`--sync-outputpath`](#sync-outputpath) to write to a separate file instead.

What it can print, and what each line means:

| Output | Meaning |
| :-- | :-- |
| `Restore complete.` | The backup was installed. There was no existing database to keep. |
| `Restore complete. Your old database was saved as storage.db.old-N.` | The backup was installed and your previous `storage.db` was kept as `storage.db.old-N` |
| `Wrote the settings backup to <path>. The active database was not changed.` | You passed [`--sync-outputpath`](#sync-outputpath), so the backup went to that file and your live database was left alone. |
| `Sign in before downloading a sync. Run --login first.` | This install is not signed in. Run [`--login`](#login) once first. |
| `--sync-download requires --sync-key.` | No [`--sync-key`](#sync-key) was given. |
| `That key does not match the backup. Nothing was changed.` | The key is wrong, so the backup could not be decrypted. |
| `The download was corrupt (checksum mismatch). Nothing was changed.` | The downloaded file failed its checksum. |
| `Sync download failed: ...` | Any other error, such as the downloaded database not validating. |

The first three are success (exit status 0), the rest are errors (exit status 1). Every error leaves your current database as it was.

#### <a id="sync-key"></a>`--sync-key`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--syncKey` | string | n/a | none |

The encryption key for [`--sync-download`](#sync-download), the same key you set when enabling Settings sync in the desktop app. Required whenever you use `--sync-download`.

#### <a id="sync-outputpath"></a>`--sync-outputpath`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--syncOutputpath` | string | n/a | none |

Write the downloaded database to this path instead of replacing the active one, used with [`--sync-download`](#sync-download). Your current `storage.db` is left untouched and the CLI prints where it wrote the file. Pointing it at the active database does the normal in-place replace.

---

## Maintenance

#### <a id="self-update"></a>`--self-update`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `--selfUpdate` | boolean | n/a | `false` |

Update the CLI to the latest release and exit. You must be signed in first ([`--login`](#login)). If you are already on the latest version it says so and changes nothing.  
If the CLI is installed in a folder your user cannot write to, run it again with the needed permissions.

---

## Built-ins

#### <a id="help"></a>`--help`, `-h`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-h` | boolean | n/a | n/a |

Show the generated help, including the live list of services and choices for your build, then exit.

#### <a id="version"></a>`--version`, `-V`

| Aliases | Type | Choices | Default |
| :-- | :-- | :-- | :-- |
| `-V` | boolean | n/a | n/a |

Print the CardinalDL version and exit.

---

## Example commands

`crunchy` is used as the example service throughout. Swap in any short name from [`--service`](#service). Replace `ID` with the real item ID.

Download a single episode (season 1, episode 5):

```
cardinaldl --service crunchy -i ID -s 1 -e 5
```

Download a whole season (episodes 1 through 24):

```
cardinaldl --service crunchy -i ID -s 1 -e 1-24
```

Download a selection of episodes (a list or a mix of lists and ranges):

```
cardinaldl --service crunchy -i ID -s 1 -e 1,3,5
cardinaldl --service crunchy -i ID -s 1 -e 1-3,7
```

Download a movie (no season or episode):

```
cardinaldl --service crunchy -i ID
```

Download a single episode by its bare episode ID (no item):

```
cardinaldl --service crunchy -e EPISODE_ID
```

Download episodes of a season by its bare season ID (no item):

```
cardinaldl --service crunchy -s SEASON_ID -e 1-5
```

List a single episode by its bare episode ID:

```
cardinaldl --service crunchy --srz EPISODE_ID
```

Search a service for a title (prints each match with its ID):

```
cardinaldl --service crunchy --search "cowboy bebop"
```

Search and write the matches to a JSON file:

```
cardinaldl --service crunchy --search "cowboy bebop" --jsonoutput results.json
```

Pick quality, dubs, and subtitles:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --vq 1080p@hevc --dublang JP,EN --dlsubs EN:full
```

Download every available dub and subtitle:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --dublang all --dlsubs all
```

Custom filename and MP4 output:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --filename "{seriesName} - {episodeNumberDD}" --outputformat mp4
```

Keep every track as its own file instead of muxing:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --skipvidmux --skipaudiomux --skipsubmux
```

List a series as JSON, with full per-track detail, using 4 workers:

```
cardinaldl --service crunchy --srz ID --full --workers 4 --jsonoutput series.json
```

List every language code:

```
cardinaldl --listlangs
```

Sign in from the command line:

```
cardinaldl --login --email "you@example.com" --password "your_cdl_password"
```

Restore your settings backup onto this machine (sign in first if this install is new):

```
cardinaldl --login --email "you@example.com" --password "your_cdl_password"
cardinaldl --sync-download --sync-key "your-encryption-key"
```

Download the backup to a separate file instead of replacing your active database:

```
cardinaldl --sync-download --sync-key "your-encryption-key" --sync-outputpath ./restored.db
```

Replace your `storage.db` with a backup thats in a different location:

```
cardinaldl --sync-download --sync-key "your-encryption-key" --sync-outputpath "/path/to/other/storage.db" --configpath "/path/to/other/storage.db"
```

Update the CLI to the latest release:

```
cardinaldl --self-update
```

Download all subtitles for the episode and keep the subtitles as individual ASS files:
```
cardinaldl --service crunchy -i ID -s 1 -e 1 --dlsubs all --novideo --noaudio --forcesubformat ass
```

Send everything for this run through a SOCKS proxy:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --proxy socks5h://127.0.0.1:1080
```

Use a proxy only for sign-in requests and download directly:

```
cardinaldl --service crunchy -i ID -s 1 -e 1 --proxy off --auth-proxy socks5h://127.0.0.1:1080
```

Show the help in German:

```
cardinaldl --help --lang de
```

Download a season and record each episode in the completed-downloads history so it shows up in the GUI:

```
cardinaldl --service crunchy -i ID -s 1 -e 1-24 --save-to-history
```

---

## How defaults work

The CLI reads the same `storage.db` as the GUI (override with [`--configpath`](#configpath)). For most settings the resolution order is:

**explicit flag > GUI stored value > built-in default.**

If you pass a flag, that wins. If you leave it out, the CLI uses whatever the GUI has configured.  
If the GUI has nothing set, it uses the built-in default in the table below.

| Setting | Flag | Falls back to (GUI) | Built-in default |
| :-- | :-- | :-- | :-- |
| Video quality | [`--videoquality`](#videoquality) | `qualityPreferences.resolutionPreference` | best available for empty slots |
| Hybrid track | [`--hybrid`](#hybrid) | `qualityPreferences.createHybridByDefault` | off |
| Audio quality | [`--audioquality`](#audioquality) | `qualityPreferences` audio priorities | service default |
| Subtitle SDH/CC variant | [`--dlsubs`](#dlsubs) tag | `qualityPreferences.sdhSubtitles` | n/a |
| Dubs | [`--dublang`](#dublang) | `defaultDubs` | none |
| Subtitles | [`--dlsubs`](#dlsubs) | `defaultSubs` | none |
| Subtitle format | [`--forcesubformat`](#forcesubformat) | `defaultSubtitleFormat` | `raw` |
| Output container | [`--outputformat`](#outputformat) | `DefaultOutputFormat` | `mkv` |
| Download path | [`--dlpath`](#dlpath) | per-service or global Movies/Series folder, else `downloadPath` | current folder |
| Complete proxy | [`--proxy`](#proxy) | per-service proxy, else global proxy | none |
| Auth proxy | [`--auth-proxy`](#auth-proxy) | per-service proxy, else global proxy | none |
| CLI language | [`--lang`](#lang) | n/a | `CARDINALDL_LANGUAGE`, else system language |
| Season | [`--season`](#season) | n/a | `1` |
| Full-listing workers | [`--workers`](#workers) | n/a | `1` |
| Save to history | [`--save-to-history`](#save-to-history) | n/a | off |
