# Pipeline Game

[![CI](https://github.com/adrianeyre/pipeline/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/pipeline/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/pipeline/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/pipeline)
[![Release](https://github.com/adrianeyre/pipeline/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/pipeline/actions/workflows/release.yml)
[![Pages](https://img.shields.io/github/deployments/adrianeyre/pipeline/github-pages?label=pages&logo=github)](https://adrianeyre.github.io/pipeline/)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/pipeline?sort=semver)](https://github.com/adrianeyre/pipeline/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React 19, Vite, SCSS

A remake of two BBC Micro classics, [Pipeline](<https://en.wikipedia.org/wiki/Pipeline_(video_game)>)
and [Repton](<https://en.wikipedia.org/wiki/Repton_(video_game)>).

## Index

- [Requirements](#Requirements)
- [Installation and Run](#Install)
- [Scripts](#Scripts)
- [Screen Shots](#Shots)
- [Play Pipeline](#Play)
- [Level Edit](#Edit)
- [Releases](#Releases)

## <a name="Requirements">Requirements</a>

Node.js 26 or newer (see `.nvmrc`) and pnpm 12 or newer.

## <a name="Install">Installation and Run</a>

```shell
$ git clone https://github.com/adrianeyre/pipeline
$ cd pipeline
$ pnpm install
$ pnpm start
```

The dev server listens on http://localhost:3000.

## <a name="Scripts">Scripts</a>

| Script                    | What it does                                   |
| ------------------------- | ---------------------------------------------- |
| `pnpm start` / `pnpm dev` | Vite dev server with hot reload                |
| `pnpm build`              | Typecheck, then build the site into `dist-web` |
| `pnpm preview`            | Serve the built site locally                   |
| `pnpm test`               | Run the Vitest suite once                      |
| `pnpm test:watch`         | Run the suite in watch mode                    |
| `pnpm test:coverage`      | Run the suite with a V8 coverage report        |
| `pnpm typecheck`          | `tsc --noEmit`                                 |
| `pnpm lint`               | ESLint over the repo                           |
| `pnpm format`             | Rewrite files with Prettier                    |
| `pnpm format:check`       | Fail if anything is unformatted (what CI runs) |

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/pipeline/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/pipeline/master/src/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/pipeline/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/pipeline/master/src/images/screenshot2.png 'Game View')

## <a name="Play">Pipeline</a>

- [Play on GitHub Pages](https://adrianeyre.github.io/pipeline/)

## <a name="Edit">Level Edit</a>

- While game is in play press `e` to toggle level edit screen
- While game is in play press `m` to display level map

Copy the map array and save it into `src/levels/level01.json`.

## <a name="Releases">Releases</a>

Every pull request and every push to `master` runs `.github/workflows/ci.yml`: formatting, lint,
typecheck, tests (with coverage sent to [Codecov](https://codecov.io/gh/adrianeyre/pipeline)) and a
build, each in its own job so they run in parallel. `CI passed` is the single check to require.

A green CI run on `master` starts `.github/workflows/release.yml`, which uses
[semantic-release](https://github.com/semantic-release/semantic-release) to read the
[conventional commits](https://www.conventionalcommits.org/) since the last tag, decide the next
version, write `CHANGELOG.md`, tag and publish a GitHub release — and then builds the bumped tree
and deploys it to GitHub Pages.
