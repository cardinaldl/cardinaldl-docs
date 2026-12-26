# CardinalDL

A simple CLI and GUI for downloading videos and music.

Last updated for: v3.11.1

## Ways to run it

| Way | Best for | Docs |
| :-- | :-- | :-- |
| GUI | First time setup, signing into services, music, scheduled downloads, everyday use | - |
| CLI | Downloading videos and scripting from a terminal | [CLI setup](./CLI/README.md), [full reference](./CLI/CDL-CLI-DOCS.md) |
| Docker | Running headless on a server, *arr integration | [Docker guide](./docker/README.md) |

You can also install CardinalDL using our linux repository. Run:

```bash
curl -fsSL https://api.cardinaldl.com/api/v1/repo/install.sh | sh
```
Repos supported are: apt, rpm and arch. Updates will be handled by your package manager.

## Start here

If you are new, start with the desktop app. You sign in and log into your streaming services there, and you set your defaults. Both the CLI and the Docker server reuse that same setup, so the GUI is the place to get everything ready.

## Documentation

- [Docker guide](./docker/README.md) - run CardinalDL as a server with settings and *arr integration.
- [CLI setup](./CLI/README.md) - get the command line tool working, including moving your config between machines.
- [CLI reference](./CLI/CDL-CLI-DOCS.md) - every flag and some example commands.
- [FAQ](./faq.md) - common login, download, schedule, music, and playback questions, plus cookie exporter recommendations and how to reach support
