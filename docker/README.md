# Running CardinalDL with Docker

The Docker image runs CardinalDL as a server. There is no desktop window. Instead you open the web UI in your browser and use it the same way you would use the desktop app. You sign in, log into your services, set your defaults, and start downloads from there.

This folder has everything you need to get going:

- `docker-compose.yaml` is a ready to use compose file.
- `.env-example` is a template for the settings you are most likely to change.

## What you need

- Docker and Docker Compose.
- A CardinalDL account.

## Quick start

1. Copy this folder (or just `docker-compose.yaml` and `.env-example`) to your server.

2. Make your own `.env` from the template and set a password:

   ```
   cp .env-example .env
   ```

   Open `.env` and set `REMOTE_ACCESS_PASSWORD` to something strong. This is the password you type to open the web UI. While you are in there, set `PUID` and `PGID` to your own user (run `id` on Linux) so your downloads are not owned by root. If you plan to use scheduled downloads, set `TZ` to your time zone too.

3. Start it:

   ```
   docker compose up -d
   ```

   The first start pulls the `cardinaldl/cardinaldl:latest` image, so it can take a minute.

4. Open `http://YOUR-SERVER-IP:4173` in a browser and enter the password from step 2.

5. Sign in to your CardinalDL account, log into the streaming services you want, and set your defaults. This is the same setup you would do in the desktop app, and it is saved so you only do it once. See Logging into services below for one exception.

## Logging into services

Most services log in right here in the web UI. Services that use a username and password, a pasted cookie, a device code, or a login link all work on the Docker server. That includes the music services.

Crunchyroll is the exception. Its login opens an OAuth sign in window, and only the desktop app can open that window. On the Docker server the Crunchyroll login button returns an error instead.

To use Crunchyroll under Docker, sign in once in the desktop app, then copy that machine's `storage.db` into `./cdl/config/storage/storage.db` next to your compose file. The Crunchyroll login is saved in that file, so it comes across and downloads work. Stop the container first, drop the file in, then start it again.

## Ports

| Port | What it is | Change it on `.env-example` with |
| :-- | :-- | :-- |
| `4173` | The web UI and the download server | `PORT` |
| `9117` | The *arr (Torznab) indexer, for Sonarr, Radarr, and Prowlarr | `ARR_PORT` |

The numbers you set only change the host side. Inside the container the app always uses 4173 and 9117.

If you do not use the *arr integration you can drop the `9117` line from the compose file.

## Volumes

Everything is a bind mount, so the files sit in a `cdl` folder next to your compose file and you can open, edit, or replace them directly.  
The folders are created on first start if they do not exist.

| Host folder | Container path | What lives there |
| :-- | :-- | :-- |
| `./cdl/config` | `/config` | Your `storage.db` (account, service logins, settings) and the `logs` folder. Keep this one. |
| `./cdl/downloads` | `/downloads` | Finished downloads (the first download root) |
| `./cdl/downloads2` | `/downloads2` | A second download root you can choose from in the web UI |
| `./cdl/temp` | `/tmp` | Work in progress files before muxing |
| `./cdl/arr/arr-torrents` | `/data/torrents` | The *arr watch folder for incoming grabs |
| `./cdl/arr/arr-completed` | `/data/completed` | The *arr completed folder |

Your `storage.db` sits at `./cdl/config/storage/storage.db` on the host. That is the one file to back up if you want to keep your account and settings, and it is the file you swap in when moving a login over from the desktop app.

The compose file ships with two download roots, `/downloads` and `/downloads2`, so you can choose where each download lands from the web UI. See [Download roots](#download-roots) for how they work and how to add more. If you only ever want one, delete the `downloads2` volume line and drop `/downloads2` from `DOWNLOAD_ROOTS`.

## Environment variables

The tunable ones are listed in `.env-example` with their defaults, so copy that to `.env` and change only what you need. You can also set any of these in the `environment` block of the compose file, or with `-e` on `docker run`. When an environment variable is set it wins over the matching setting in the web UI, and in most cases the web UI will show that the value is locked by the environment.

### Core

| Variable | Default | What it does |
| :-- | :-- | :-- |
| `PORT` | `4173` | Port the web UI and download server listen on |
| `CONFIG_PATH` | `/config` | Base folder for `storage.db` and other data. The image sets this for you. |
| `DOWNLOAD_ROOTS` | `/downloads,/downloads2` (set by the compose file) | Comma list of folders you are allowed to download into and can choose from in the web UI. The first one becomes your default download path on first start. See [Download roots](#download-roots). |
| `DOWNLOAD_PATH` | none | Legacy single download root. Still honored as a fallback when `DOWNLOAD_ROOTS` is not set, so older setups keep working. Prefer `DOWNLOAD_ROOTS`. |
| `TEMP_PATH` | `/tmp` | Where in progress files go. Written into your settings on start. |
| `LISTEN_ADDRESS` | `0.0.0.0` | Address the server binds to. The default listens on every interface, which is what you want inside a container. Advanced. |

### Time zone

| Variable | Default | What it does |
| :-- | :-- | :-- |
| `TZ` | `Etc/UTC` (set by the compose file) | Time zone used for scheduled downloads and log times, for example `Europe/Berlin`. See [Scheduled downloads](#scheduled-downloads). |

### Permissions

These control the user the container runs as and the permissions on the files it creates. See [File ownership and permissions](#file-ownership-and-permissions) for the full picture.

| Variable | Default | What it does |
| :-- | :-- | :-- |
| `PUID` | `1000` | User ID the app runs as, and that downloaded files are owned by on the host |
| `PGID` | `1000` | Group ID the app runs as, and that downloaded files are owned by on the host |
| `UMASK` | `022` | Permission mask for files and folders the app creates. `022` gives `755` folders and `644` files. |

### Remote access

| Variable | Default | What it does |
| :-- | :-- | :-- |
| `REMOTE_ACCESS_PASSWORD` | none | The password for the web UI. See Web UI password below. |

### *arr integration

| Variable | Default | What it does |
| :-- | :-- | :-- |
| `ARR_INTEGRATION_ENABLED` | `false` | Turn the Torznab indexer on or off. Off by default, set it to `true` in `.env` to enable. |
| `ARR_PORT` | `9117` | Port for the Torznab indexer |
| `ARR_TORRENT_FOLDER` | `/data/torrents` | Folder watched for incoming `.torrent` grabs |
| `ARR_WATCH_FOLDER` | `/data/completed` | Folder where finished files are placed for the *arr app to import |
| `ARR_API_KEY` | auto | API key for the indexer. If you do not set one, a random key is created and printed in the container logs on start. |
| `ARR_DUB_LANGUAGES` | your defaults | Comma list of dub languages for *arr grabs, for example `JP,EN`. Falls back to your default dubs. |
| `ARR_SUBTITLE_LANGUAGES` | your defaults | Comma list of subtitle languages for *arr grabs. Falls back to your default subs. |

## Web UI password

The web UI is protected by a password so that only you can reach it.

- Set `REMOTE_ACCESS_PASSWORD` to choose the password. While this variable is set you cannot change the password from inside the web UI, because the environment controls it.
- If you leave it empty, CardinalDL creates a random password on first start and saves it. It is printed in the container logs on every start as `Remote access password: ...`. Run `docker compose logs server` to find it.
- The password is printed there even when you set your own, and it is saved in the log files and support packages too. Remove it before you share container logs publicly, and only send support packages to our support team.
- If you ever set the password from inside the web UI rather than the environment, it needs to be at least 8 characters.

## Download roots

A download root is a folder the server is allowed to write into. `DOWNLOAD_ROOTS` is a comma list of them, and the compose file ships with two: `/downloads` and `/downloads2` (mapped to `./cdl/downloads` and `./cdl/downloads2` on the host).

The first root is used as your default download path on first start, unless you already have one saved.

To add another root:

1. Add a bind mount for it in the compose file, for example `- ./cdl/movies:/movies`.
2. Append its container path to `DOWNLOAD_ROOTS`, for example `DOWNLOAD_ROOTS: /downloads,/downloads2,/movies`.
3. Recreate the container with `docker compose up -d`. New roots are created and ownership is set to `PUID:PGID` on start.

To use a single root, keep one entry in `DOWNLOAD_ROOTS` and remove the extra volume line.

Music goes to a `Music` folder inside your default download path unless you change it under Settings > Downloads > Music. If you do change it, pick a path inside one of your mounted folders. The web UI does not check this for music, and files written anywhere else are lost when the container is recreated.

## Scheduled downloads

Schedules check a series for new episodes and add them to the queue. They run inside the container, so it has to be running at check time. If the queue is paused, new episodes wait in it until you resume.

Check times use the container's time zone, not your browser's. That is UTC unless you set `TZ` in your `.env`:

```
TZ=Europe/Berlin
```

If your compose file is from an older version of this guide, also add `TZ: ${TZ:-Etc/UTC}` to its `environment` block. Then run `docker compose up -d` to apply it. The schedule screen shows which time zone it is using.

See the [FAQ](../faq.md#general-schedules) for how to create a schedule.

## File ownership and permissions

By default the container starts as root, then drops to `PUID:PGID` (default `1000:1000`) before running the app. Your downloaded files, config, and temp files end up owned by that user on the host, so set `PUID`/`PGID` to your own user to avoid root-owned files. On Linux, run `id` to find your values.

On start, the container sets ownership of the config, temp, download roots, and *arr folders to `PUID:PGID`, so a fresh bind mount comes out owned by you.

`UMASK` (default `022`) sets the permissions on files and folders the app creates. `022` gives `755` folders and `644` files (owner write, everyone read). Set something like `002` if you want group members to be able to write too. An invalid value is ignored with a warning and the default is used.

If you instead start the container as a specific user (compose `user:` or `docker run --user`), it runs as that user directly: the `PUID`/`PGID` switch and the ownership fixup are skipped, though `UMASK` still applies.

## *arr integration (Sonarr, Radarr, Prowlarr)

CardinalDL can act as a Torznab indexer, which lets Sonarr, Radarr, or Prowlarr search and grab from it like any other indexer.

It is off by default. To use it, set `ARR_INTEGRATION_ENABLED=true` in your `.env`. Then point your *arr app at:

```
http://YOUR-SERVER-IP:9117/api?apikey=YOUR-API-KEY
```

Find the API key in the container logs on start, or set your own with `ARR_API_KEY`. The two data folders (`/data/torrents` and `/data/completed`) are shared between CardinalDL and your *arr app. Grabs land as files in the torrent folder, CardinalDL downloads them, and the finished files show up in the completed folder ready to import.

If you never use *arr, you can also remove the `9117` port line and the two `/data` mounts from the compose file to keep things tidy.

## Logs

Use `docker compose logs server` for the container output. CardinalDL also writes daily log files to `./cdl/config/logs` on the host.

When you need help, download a support package from Settings > Logs in the web UI and attach it to your ticket. See the [FAQ](../faq.md#troubleshooting) for what is in it.

## Updating

```
docker compose pull
docker compose up -d
```

Your account, settings, and downloads live in those bind-mounted folders, so they survive an update.
