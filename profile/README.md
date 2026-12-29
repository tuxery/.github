# Tuxery

**Tuxery** is a free site that lists apps and games for Linux. For each one, it shows the ways
to install it and sends you to the store that provides it.

Tuxery doesn't sell, install or host anything itself. It reads the lists of Flathub, the Snap
Store, the AppImage community, game stores and some twenty distributions. It then recognizes the
same app across all of them and shows it once, on one card.

The site is in private beta.

## Repositories

| Repository | Role |
| --- | --- |
| [`app`](https://github.com/tuxery/app) | The website |
| [`catalog`](https://github.com/tuxery/catalog) | The data: the code that reads each source, groups the same app into one card and publishes the result |
| [`.github`](https://github.com/tuxery/.github) | Shared GitHub defaults, community files, and this profile |
| [`.dev`](https://github.com/tuxery/.dev) | Shared VS Code workspace, devcontainer, and AI guidance |

The code is free software, under the AGPL-3.0-or-later license.

## Principles

- No favorite distribution. Every source is shown side by side.
- One card per app, however many places offer it.
- Everything shown comes from a source. Nothing is made up.
- Nothing is installed through Tuxery. Every Install button sends you to the source itself.

## Roadmap

We track work on the [Tuxery GitHub Project](https://github.com/orgs/tuxery/projects/1) instead
of local TODO/ROADMAP files.
