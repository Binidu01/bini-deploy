# bini-deploy

[![npm version](https://img.shields.io/npm/v/bini-deploy?color=00CFFF&labelColor=0a0a0a&style=flat-square)](https://www.npmjs.com/package/bini-deploy)
[![npm downloads](https://img.shields.io/npm/dm/bini-deploy?color=00CFFF&labelColor=0a0a0a&style=flat-square)](https://www.npmjs.com/package/bini-deploy)
[![license](https://img.shields.io/npm/l/bini-deploy?color=00CFFF&labelColor=0a0a0a&style=flat-square)](https://www.npmjs.com/package/bini-deploy)
[![node](https://img.shields.io/node/v/bini-deploy?color=339933&labelColor=0a0a0a&style=flat-square)](https://nodejs.org)
[![typescript](https://img.shields.io/badge/typescript-ready-3178c6?labelColor=0a0a0a&style=flat-square)](https://www.typescriptlang.org)

[![node](https://img.shields.io/badge/node-supported-339933?labelColor=0a0a0a&style=flat-square&logo=nodedotjs&logoColor=white)](#web-deployment)
[![netlify](https://img.shields.io/badge/netlify-supported-00C7B7?labelColor=0a0a0a&style=flat-square&logo=netlify&logoColor=white)](#web-deployment)
[![vercel](https://img.shields.io/badge/vercel-supported-ffffff?labelColor=0a0a0a&style=flat-square&logo=vercel&logoColor=white)](#web-deployment)
[![cloudflare workers](https://img.shields.io/badge/cloudflare%20workers-supported-F38020?labelColor=0a0a0a&style=flat-square&logo=cloudflare&logoColor=white)](#web-deployment)
[![deno deploy](https://img.shields.io/badge/deno%20deploy-supported-70ffaf?labelColor=0a0a0a&style=flat-square&logo=deno&logoColor=white)](#web-deployment)
[![static hosts](https://img.shields.io/badge/static%20hosts-dist%20only-ffffff?labelColor=0a0a0a&style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMyAzaDE4YTEgMSAwIDAgMSAxIDF2NmExIDEgMCAwIDEtMSAxSDNhMSAxIDAgMCAxLTEtMVY0YTEgMSAwIDAgMSAxLTF6bTAgMTBoMThhMSAxIDAgMCAxIDEgMXY2YTEgMSAwIDAgMS0xIDFIM2ExIDEgMCAwIDEtMS0xdi02YTEgMSAwIDAgMSAxLTF6TTUuNSA1LjRhMS42IDEuNiAwIDEgMCAwIDMuMiAxLjYgMS42IDAgMCAwIDAtMy4yem0wIDEwYTEuNiAxLjYgMCAxIDAgMCAzLjIgMS42IDEuNiAwIDAgMCAwLTMuMnoiLz48L3N2Zz4%3D)](#static-hosts-publish-only-dist)
[![tauri](https://img.shields.io/badge/tauri-desktop%20%C2%B7%20android%20%C2%B7%20ios-24C8DB?labelColor=0a0a0a&style=flat-square&logo=tauri&logoColor=white)](#native-deployment)
[![github actions](https://img.shields.io/badge/github%20actions-workflows-2088FF?labelColor=0a0a0a&style=flat-square&logo=githubactions&logoColor=white)](#native-deployment)

Deployment CLI for Bini.js projects. One command prepares your project for a host or a native build, then commits and pushes it to a branch of your GitHub repository.

| Target | What `bini-deploy` does |
| --- | --- |
| Web: Node, Netlify, Vercel, Cloudflare Workers, Deno Deploy | Generates the API entry and the host configuration, then pushes the project |
| Web: static host | Pushes only the built `dist/` folder to a branch you choose |
| Native: desktop, Android, iOS | Copies the GitHub Actions workflows, uploads signing secrets, then pushes the project |

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Running the CLI](#running-the-cli)
- [Options](#options)
- [Interactive and non-interactive runs](#interactive-and-non-interactive-runs)
- [Web deployment](#web-deployment)
  - [Static hosts: publish only dist/](#static-hosts-publish-only-dist)
- [Native deployment](#native-deployment)
- [Git and GitHub](#git-and-github)
- [Dry run](#dry-run)
- [Generated files and cleanup](#generated-files-and-cleanup)
- [Programmatic API](#programmatic-api)
- [Exit codes](#exit-codes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Features

- **Web hosts.** Node, Netlify, Vercel, Cloudflare Workers, and Deno Deploy, plus a static mode that pushes only the built `dist/` folder to a branch you choose.
- **Native targets.** Desktop (Windows, macOS, and Linux from one workflow), Android, and iOS, through GitHub Actions workflow templates.
- **API entry generation.** For hosts that need one, writes a small entry that imports `fetch()` from the compiled API bundle `dist/api/index.mjs`.
- **Standard SPA fallback.** Every host is configured with the usual single-page-app rule: a prerendered page or file is served as it is, and any other page URL gets the SPA shell. No rewrite file is added to your build output.
- **TypeScript or JavaScript.** Entries are written as `.ts` or `.js` depending on the project.
- **SSG-aware.** Detects `bini-ssg` and points the fallback to `200.html` instead of `index.html`.
- **Reads your project.** The Vite `base` and the list of API routes come from your own `vite.config` and `bini-router`, so the generated files match the build.
- **Safe overwrites.** Files it writes carry a marker comment (or, for JSON, a recognizable shape). Cleanup and overwrite checks only touch files it generated.
- **Secrets stay out of git.** Before staging, untracked `.env` files, signing certificates, and `node_modules` are added to `.gitignore`.
- **Signing secrets.** Uploads values from `.env.signing` as GitHub repository secrets with the GitHub CLI, filtered by the selected native targets.
- **Branch selection.** Pick the branch to push to with `--branch`, or choose from the remote's branches interactively.
- **Dry run.** Preview what would be written or removed without pushing.

## Requirements

| Requirement | Notes |
| --- | --- |
| Node.js | A version whose `node:util` provides `styleText` and `parseArgs` |
| `git` | Used through `simple-git` for every git operation |
| A GitHub repository | A GitHub URL such as `https://github.com/user/my-app` |
| Git credentials | Pushes use git over HTTPS. The CLI recommends Git Credential Manager (see [Troubleshooting](#troubleshooting)) |
| GitHub CLI (`gh`), logged in | Only for native deploys that upload signing secrets |
| `create-bini-app` | Only for the optional signing step (`create-bini-app sign <target> --ci-only`). Resolved from `node_modules/.bin`, otherwise run through your package manager's runner |
| A Bini.js project | For native deploys the CLI warns when `bini-router` is not in `package.json` |

`bini-deploy` depends on `@clack/prompts`, `simple-git`, and `cross-spawn`. Output colors follow `NO_COLOR` and `FORCE_COLOR`.

## Installation

Install it as a development dependency of your Bini.js project:

```bash
npm install --save-dev bini-deploy
```

```bash
pnpm add --save-dev bini-deploy
```

```bash
yarn add --dev bini-deploy
```

```bash
bun add --dev bini-deploy
```

You can also run it without installing it. See [Running the CLI](#running-the-cli).

## Quick start

The examples in this document write the command as `bini-deploy`. Run it with your package manager as shown in [Running the CLI](#running-the-cli).

```bash
# Interactive: choose platform, host, repository and branch
bini-deploy

# Web host, no prompts
bini-deploy --platform web --hosting vercel --repo https://github.com/user/my-app --yes

# Only the built dist/ folder, to a branch you choose
bini-deploy --platform web --hosting static --repo https://github.com/user/my-app --branch site -m "Publish" --yes

# Desktop, Android and iOS builds on GitHub Actions
bini-deploy --platform desktop,android,ios --repo https://github.com/user/my-app --yes

# Preview what would change, without writing or pushing anything
bini-deploy --platform web --hosting netlify --repo https://github.com/user/my-app --dry-run

# Only write the API entry file for a host
bini-deploy --generate-entry netlify
```

## Running the CLI

| Package manager | Installed in the project | Without installing |
| --- | --- | --- |
| npm | `npx bini-deploy` | `npx bini-deploy` |
| pnpm | `pnpm exec bini-deploy` | `pnpm dlx bini-deploy` |
| Yarn | `yarn bini-deploy` | `yarn dlx bini-deploy` (Yarn 2 and newer) |
| Bun | `bunx bini-deploy` | `bunx bini-deploy` |

Every option in the [Options](#options) table can be added to any of these commands, for example `npx bini-deploy --platform web --hosting vercel --repo https://github.com/user/my-app --yes`.

**As a package script.** Add a script to `package.json`:

```json
{
  "scripts": {
    "deploy": "bini-deploy"
  }
}
```

and pass options to it with your package manager's usual syntax:

| Package manager | Command |
| --- | --- |
| npm | `npm run deploy -- --dry-run` |
| pnpm | `pnpm run deploy -- --dry-run` |
| Yarn | `yarn deploy --dry-run` |
| Bun | `bun run deploy --dry-run` |

> **pnpm:** pnpm has its own built-in `deploy` command (it deploys a workspace package) and reads flags such as `--help` itself. `pnpm deploy --help` therefore prints pnpm's help, and `pnpm deploy --platform web ...` can be rejected before your script starts. Use `pnpm run deploy -- <options>`, `pnpm exec bini-deploy <options>`, or give the script another name.

## Options

| Option | Description |
| --- | --- |
| `--platform <targets>` | `web`, or any of `desktop`, `android`, `ios` (comma-separated). `web` cannot be combined with the others. `windows`, `macos`, and `linux` are accepted as aliases of `desktop` and print a warning |
| `--hosting <name>` | Web only: `node`, `netlify`, `vercel`, `cloudflare`, `deno`, `static` (not case-sensitive). With `--yes` it defaults to `node`. Any other value is an error |
| `--repo <url>` | GitHub repository URL |
| `--branch`, `-b <name>` | Branch to push to. Default: the remote's default branch, otherwise `main`. Interactive runs show a list of the remote's branches. |
| `--generate-entry <host>` | Generate the production entry file only (`netlify`, `vercel`, `cloudflare`, `deno`; not case-sensitive) and exit. `node` and any other value are an error |
| `--message`, `-m <text>` | Commit message. Default: `chore: add deployment configuration` (prompted for in interactive runs) |
| `--dry-run` | Show what would be written, removed, and pushed, but do nothing |
| `--yes`, `-y` | Skip prompts. Requires `--platform` and `--repo` |
| `--help`, `-h` | Print help |

Unknown options, and unknown values for `--hosting` or `--generate-entry`, are an error. They are rejected before any file is written or removed.

The repository can be written in any common GitHub form: `https://github.com/owner/repo`, with or without `www`, a trailing slash, or `.git`, and `git@github.com:owner/repo.git` or `ssh://git@github.com/owner/repo`. It is normalized to `https://github.com/owner/repo`, and any credentials in the URL are dropped so they are never printed or stored. Owner and repository names may contain letters, digits, `_`, `.`, and `-`.

## Interactive and non-interactive runs

**Interactive** (a TTY on stdin and stdout, no `--yes`):

1. Choose platforms (Web, Desktop, Android, iOS). Web cannot be combined with the others.
2. For web, choose a hosting provider.
3. The repository comes from the existing `origin` remote when it is a GitHub repository; otherwise you are asked for the URL.
4. Choose the branch (see [Branch selection](#branch-selection)).
5. A summary is printed and you confirm before anything is written or pushed.

**Non-interactive** (`--yes`): `--platform` and `--repo` are required, and the branch comes from `--branch` or the remote default. Without `--yes` and without a TTY the CLI exits with an error asking you to pass `--yes` with the required options.

## Web deployment

For hosts other than Node, `bini-deploy` generates an API entry (when needed) and a hosting configuration. It then removes files it generated earlier for other hosts, stages everything, commits, and pushes.

### Common behavior

- **API entry.** Imports `dist/api/index.mjs`, which `bini-router` writes during the build and which exports `fetch(request, env?, ctx?)`. Routing, CORS, and base handling live in that bundle, not in the entry.
- **No API routes.** Whether the project has API routes is read from your own `bini-router`, with the same scan the router uses (falling back to a built-in scan of `src/app/api` when `bini-router` cannot be loaded). With no routes, no API entry is written, and one left over from an earlier run is removed, except for Deno, whose entry is also its static file server.
- **Language.** `.ts` entries are written when `src/main.tsx` or `src/main.ts` exists, or, with no `src/main.*`, when `tsconfig.json` exists or `src/app` contains `.ts` or `.tsx` files. Otherwise `.js` is used.
- **Vite `base`.** Read from your own `vite.config`, so values such as `base: process.env.X` and function configs work. If Vite cannot be loaded, it falls back to `BINI_BASE`, `VITE_BASE`, or `BASE`, then to a `base: '…'` string literal in `vite.config.ts`, `.js`, `.mts`, or `.mjs`. The value is normalized to a leading slash without a trailing one (empty for `/`, `.`, or `./`).
- **Package manager.** Detected from the lockfile (`bun.lockb`, `bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`), defaulting to npm. It is used for the build command written into configs and in the printed next steps.
- **`bini-ssg`.** When `bini-ssg` is in `dependencies` or `devDependencies`, page fallbacks point to `200.html`, the SPA shell that `bini-ssg` writes. Without it, they point to `index.html`.
- **Existing configs.** A config file that exists and was not generated by `bini-deploy` is left untouched, with a warning.

### The fallback rule

All hosts follow the same order, which is also how `vite preview` and `bini-server` behave:

1. A real file, or a prerendered page (`about/index.html`), is served as it is.
2. Any other page URL gets the SPA shell with status 200: `200.html` for `bini-ssg` builds, `index.html` for a plain SPA. The client router renders the matching page or its not-found page.
3. Requests for missing files with an asset extension, such as `/missing.js`, are not rewritten.

### Per host

| Host | Files | Details |
| --- | --- | --- |
| Node | None | The next steps point to your `build` and `start` scripts and to `bini-server`, which listens on `$PORT` (default 3000) |
| Netlify | `netlify/functions/api.mjs` (API routes only), `netlify.toml`, and (without `bini-ssg`) `netlify/edge-functions/spa-fallback.ts` or `.js` | The function calls `api.fetch(request)` and declares the paths `<base>/api` and `<base>/api/*`. `netlify.toml` sets the build command and `publish = "dist"`, adds `included_files = ["dist/api/**"]` when the project has API routes, and with `bini-ssg` adds a `[[redirects]]` rule from `/*` to `/200.html` with status `200`. Redirects that are not forced never override existing files, so prerendered pages and assets win. Without `bini-ssg` the edge function rewrites page requests that would 404 to `<base>/index.html` and excludes `<base>/api/*` |
| Vercel | `api/index.ts` or `.js` (API routes only), `vercel.json`, and `api/tsconfig.json` for TypeScript projects with API routes | The entry exports `{ fetch }` that calls `api.fetch(request)`. `vercel.json` has `buildCommand` and `rewrites`: `<base>/api/(.*)` to `<base>/api/index` when the project has API routes, then page paths without a file extension to `<base>/200.html` (with `bini-ssg`) or `<base>/index.html`. Vercel applies rewrites only when no file matches |
| Cloudflare Workers | `worker.ts` or `.js` (API routes only), `wrangler.toml`, `public/.assetsignore` | The Worker sends `<base>/api` and `<base>/api/*` to `api.fetch(request, env, ctx)` and everything else to `env.ASSETS.fetch(request)`. `wrangler.toml` has `name` (derived from the repository name, lowercased and sanitized to at most 63 characters, falling back to `my-app`), `main` and `compatibility_flags = ["nodejs_compat"]` when there are API routes, `compatibility_date = "2025-04-09"`, `keep_vars = true`, and an `[assets]` section with `directory = "./dist"`, `binding = "ASSETS"` and `run_worker_first = ["<base>/api/*"]` (API routes only), and `not_found_handling = "single-page-application"`. `public/.assetsignore` gets `/api/` and `/.bini/`, and existing lines are kept |
| Static host | None. Nothing in your project is written or removed | Pushes the contents of `dist/` to the branch you choose, and nothing else. See [Static hosts](#static-hosts-publish-only-dist) |
| Deno Deploy | `server/index.ts` or `.js` | A static server for `dist/` that also serves the API when the project has API routes. It listens on `PORT` (default 3000). For each request it strips the base, never serves `/api` or `/.bini` as files, and then serves, in order, an existing file, `<path>/index.html`, `200.html` with status 200, `404.html` with status 404, and `index.html` for a plain SPA. A missing file with a known asset extension is a 404. Paths containing `..`, `\`, or a null byte get the not-found response. No separate config file is written |

Cloudflare has no setting that points to `200.html`. Its single-page-app mode serves `index.html` with status 200 for any request that does not match a file. In a `bini-ssg` build that file is the pre-rendered home page, so a URL that was not pre-rendered shows it briefly before the client router renders the right page. All other hosts serve the empty `200.html` shell.

The generated entries start with a marker comment and `// @ts-nocheck`, so TypeScript does not need declarations for the `.mjs` bundle.

### Static hosts: publish only dist/

Use `--hosting static` to push only the built files. Your source code is not pushed.

```bash
npm run build   # or the build command of your package manager
bini-deploy --platform web --hosting static --repo https://github.com/user/my-app --branch site -m "Publish" --yes
```

You choose the branch and the commit message, the same way as for the other hosts:

- **Branch:** `--branch`, or in interactive runs a list of the remote's branches with the default pre-selected and a "New branch..." entry. With `--yes` and no `--branch`, the remote's default branch (else `main`) is used, which the safety check below then refuses.
- **Commit message:** `--message` / `-m`, or a prompt in interactive runs (Enter keeps `chore: publish dist`).

What happens:

1. `dist/` must exist, so run your build first. With no `index.html` in it, a warning is printed.
2. The contents of `dist/` are copied to a temporary folder. **Excluded from the push:** `dist/api/` (the compiled API, which a static host cannot run) and `dist/.bini/`. A `.nojekyll` file is added when it is missing, so GitHub Pages does not run Jekyll on the files; other hosts ignore it.
3. That folder gets its own one-commit history and is pushed to the branch with a force push.
4. Your project's own git repository, working tree and branches are never touched, and no file in your project is written or removed.

The branch is replaced on every publish, so it must not hold anything you want to keep. If you pick `main`, `master`, the repository's default branch, or the branch you currently have checked out, interactive runs ask for an explicit confirmation (the default answer is No), and runs without prompts refuse.

`--dry-run` shows the target branch and repository without pushing.

After publishing, the CLI prints two next steps: that only `dist/` was pushed, to the branch you chose, and that you should connect the GitHub repo to your static server.

### Next steps

After a successful web deploy the CLI prints host-specific next steps: the build command, publish or entrypoint settings, where to add environment variables, and for Cloudflare the `wrangler deploy` command.

## Native deployment

Native deploys target `desktop`, `android`, and `ios`. The CLI:

1. **Verifies the project.**
   - `src-tauri/tauri.conf.json` must exist, otherwise the run fails with instructions to run `create-bini-app add <desktop|android|ios>`.
   - `@tauri-apps/cli` must be in `dependencies` or `devDependencies`.
   - A warning is printed when `bini-router` is missing from `package.json`, or when `package.json` has none of the expected build scripts for a target (`tauri:build` / `tauri:<target>:build` / `<target>:build`).
2. **Removes generated web hosting files** (see [Generated files and cleanup](#generated-files-and-cleanup)).
3. **Copies workflow templates** from the package's own `templates/workflows` folder into `.github/workflows/`: `desktop.yml`, `android.yml`, and `ios.yml` for the selected targets. Existing files with those names are overwritten. A missing template is an error.
4. **Offers signing setup.** If `.env.signing` is missing or has no values: interactive runs ask whether to run `create-bini-app sign <target> --ci-only` for each selected target (Windows, macOS, and Linux under `desktop`, plus Android and iOS); non-interactive runs print a warning that CI builds will be unsigned.
5. **Uploads signing secrets** with `gh secret set <NAME> -R <owner/repo>` for the values in `.env.signing` that belong to the selected targets. It checks that `gh` is installed first, normalizes line endings, and trims the RPM and GPG keys. Failures are reported per secret, with a link to the repository's secrets page.
6. **Pushes** the project to GitHub.

Secret names uploaded per signing target:

| Target | Secrets |
| --- | --- |
| Windows | `WINDOWS_CERTIFICATE`, `WINDOWS_CERTIFICATE_PASSWORD`, `WINDOWS_PUBLISHER` |
| macOS | `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`, `KEYCHAIN_PASSWORD`, `APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_P8`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID` |
| Linux | `GPG_PRIVATE_KEY`, `SIGN`, `SIGN_KEY`, `APPIMAGETOOL_FORCE_SIGN`, `TAURI_SIGNING_RPM_KEY`, `APPIMAGETOOL_SIGN_PASSPHRASE`, `TAURI_SIGNING_RPM_KEY_PASSPHRASE`, `LINUX_PUBLISHER` |
| Android | `ANDROID_KEY_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_PUBLISHER` |
| iOS | `IOS_CERTIFICATE`, `IOS_CERTIFICATE_PASSWORD`, `IOS_MOBILE_PROVISION`, `APPLE_DEVELOPMENT_TEAM`, `APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_P8` |

`.env.signing` uses `KEY=value` lines. Values written in POSIX single quotes (including multi-line values) are decoded before upload. The file is read from the project root. `bini-deploy` adds an untracked `.env.signing` to `.gitignore` before staging (see [Git and GitHub](#git-and-github)).

## Git and GitHub

All git work goes through `simple-git`.

1. **Repository.** If there is no `.git` folder, `git init --initial-branch <branch>` runs and `origin` is added. If `.git` exists, an existing `origin` is used; otherwise `origin` is added with the repository URL.
2. **Branch switching.** Before staging, the current branch is compared with the target:
   - the target is checked out when it exists locally;
   - in a repository with no commits, the unborn branch is renamed to the target;
   - otherwise the target is created from the current work (your current branch is not renamed).
3. **Secrets stay out of git.** Before staging, untracked `.env` files (except `.env.example`, `.env.sample`, `.env.template`, and `.env.default`), signing certificates and keys (`.pfx`, `.p12`, `.jks`, `.keystore`, `.p8`, `.mobileprovision`), and `node_modules` are added to `.gitignore`, with a warning. A secret file that is already tracked is reported with the `git rm --cached` command to remove it from the index.
4. **Stage.** `git add --all` stages everything not ignored.
5. **Identity.** If `user.name` or `user.email` is not configured, interactive runs prompt for them and set them for the repository; non-interactive runs fail with instructions.
6. **Commit.** Uses `--message`, a prompt (interactive, default `chore: add deployment configuration`), or the default. With nothing to commit it continues.
7. **Push.** `git push origin HEAD:<branch> --set-upstream`.
8. **Rejected push.** If the remote has commits you don't have:
   - Interactive runs fetch the branch, explain that the merge keeps your local version of any conflicting file (`--allow-unrelated-histories -X ours`), and merge and push only after you confirm. If the merge fails, the commands to finish manually are printed.
   - Non-interactive runs never merge. They stop with the commands to run yourself, because the merge could discard remote changes.

Push errors are classified: authentication problems print a Git Credential Manager setup guide, a missing repository prints a "repository not found" message, and anything else prints the raw git error.

### Branch selection

The branch is chosen once, after the answers are validated:

1. `--branch` / `-b`, if given. The name must be a valid git branch name; if the branch does not exist on the remote yet, a note says it will be created.
2. Otherwise, in an interactive run, a list of the remote's branches (read with `git ls-remote --heads`), with the remote's default branch pre-selected and a "New branch..." entry.
3. Otherwise, the remote's default branch (read with `git ls-remote --symref <remote> HEAD`), or `main` when the repository is empty or unreachable.

The lookup uses `origin` when the project already has it, otherwise the repository URL. It needs the same credentials as pushing; for a private repository without credentials the list is empty and the CLI falls back to `main`.

## Dry run

With `--dry-run`, nothing is pushed and no secrets are uploaded.

- **Web (non-Node hosts).** Logs that the entry and configuration would be generated and lists generated files from other hosts that would be removed.
- **Web (Node).** Lists generated hosting files that would be removed.
- **Web (static).** Shows the branch and repository that `dist/` would be published to.
- **Native.** Lists the workflow files that would be written and the generated web files that would be removed, and notes that secrets would be uploaded.

Interactive dry runs skip the final confirmation.

## Generated files and cleanup

Every generated file contains `Auto-generated by bini-deploy`. JSON files cannot hold a comment, so they are recognized by their content: `vercel.json` when it has only `buildCommand`, `rewrites`, and (from older versions) `base`, and `api/tsconfig.json` when it extends `../tsconfig.json` with an empty `types` list.

When you deploy to a host, files generated earlier for the other hosts are removed:

| Host | Files checked for removal |
| --- | --- |
| Netlify | `netlify/functions/api.mjs`, `netlify/edge-functions/spa-fallback.ts` / `.js`, `netlify/edge-functions/api.ts` / `.js`, `netlify.toml` |
| Vercel | `api/index.ts` / `.js`, `api/tsconfig.json`, `vercel.json` |
| Cloudflare | `worker.ts` / `.js`, `wrangler.toml` |
| Deno | `server/index.ts` / `.js` |

Empty `netlify/functions`, `netlify/edge-functions`, `netlify`, `api`, and `server` folders are removed afterwards. Choosing Node or a native target removes all of the above. Choosing `static` removes nothing. For the selected host, the entry generated for the other language (`.ts` vs `.js`) is removed. `public/.assetsignore` is not removed.

## Programmatic API

```ts
import { generateProductionEntry } from 'bini-deploy'
import type { Platform, NonNodePlatform, NativeTarget, SigningTarget, DeployAnswers } from 'bini-deploy'
```

| Export | Description |
| --- | --- |
| `generateProductionEntry(platform: NonNodePlatform, apiDir?: string): Promise<void>` | Writes the API entry for a host (the same as `--generate-entry`). It reads the Vite base and the API routes from your project first. `apiDir` defaults to `src/app/api` under the current working directory |
| `Platform` | `'node' \| 'netlify' \| 'vercel' \| 'cloudflare' \| 'deno' \| 'static'` |
| `NonNodePlatform` | The hosts that get a generated API entry: `Platform` without `'node'` and `'static'` |
| `NativeTarget` | `'desktop' \| 'android' \| 'ios'` |
| `SigningTarget` | `'windows' \| 'macos' \| 'linux' \| 'android' \| 'ios'` |
| `DeployAnswers` | The resolved answers: `platform`, `targets`, `webHosting`, `githubRepo`, `projectName`, `skipPrompts`, `commitMessage`, `branch` |

The CLI only runs when the module is executed as the main script, not when it is imported. Host names are checked by the CLI options, not by `generateProductionEntry`, which relies on the `NonNodePlatform` type.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success, `--help`, or `--generate-entry` completed |
| `1` | An error (invalid options, failed deployment, missing TTY without `--yes`) |
| `130` | Cancelled with a prompt cancel or `SIGINT` |
| `143` | `SIGTERM` |

## Troubleshooting

### `Unknown hosting` or `Unknown host ... for --generate-entry`

The value is not one of the listed hosts. `--hosting` accepts `node`, `netlify`, `vercel`, `cloudflare`, and `deno`. `--generate-entry` accepts the same list without `node`, because Node needs no entry file.

### `pnpm deploy --help` shows pnpm's help, or pnpm rejects a flag such as `--generate-entry`

`deploy` is also a built-in pnpm command, and pnpm handles the flags first. Use `pnpm exec bini-deploy <options>` or `pnpm run deploy -- <options>` (see [Running the CLI](#running-the-cli)).

### `dist/ was not found or is empty`

`--hosting static` publishes the build output, so build first (for example `npm run build`) and run `bini-deploy` again.

### `Refusing to publish dist/ to "<branch>"`

The branch is `main`, `master`, the repository's default branch, or the branch you have checked out, and publishing would replace it with the contents of `dist/`. Without prompts this is refused. Pass a different branch with `--branch`.

### `--platform is required when using --yes flag` or `--repo is required when using --yes flag`

Non-interactive runs need both options.

### `Interactive mode requires a TTY`

There is no terminal. Pass `--yes` with `--platform` and `--repo`.

### `Invalid GitHub repository URL`

The URL must point to `github.com/<owner>/<repo>`. The same check applies to an `origin` URL read from an existing repository; an `origin` that is not a GitHub URL is ignored with a warning.

### `Invalid branch name`

`--branch` must be a valid git branch name and must not start with `-`.

### A dynamic URL returns 404 after deploying

The host is not using the generated fallback. Check that `netlify.toml`, `vercel.json`, `wrangler.toml`, or `server/index.ts` was generated and committed, and that your own config file did not block it (see below). The URL must also not be a missing file with an extension, such as `/missing.js`.

### `<file> already exists and was not generated by bini-deploy`

The existing config was left untouched. Merge the settings by hand, or remove the file and run again.

### A URL that was not pre-rendered shows the home page briefly on Cloudflare

Cloudflare's single-page-app mode serves `index.html`, which is the pre-rendered home page in a `bini-ssg` build. The client router then renders the right page. Other hosts serve the empty `200.html` shell.

### `Could not read the route list` or API routes not detected

`bini-deploy` asks your project's `bini-router` for the API routes and your `vite` for the base. If either cannot be loaded, it falls back to a built-in scan and to environment variables or a literal `base` in the config. Install dependencies and run again.

### `No Tauri project found`

Native deploys need `src-tauri/tauri.conf.json`. Run `create-bini-app add <desktop|android|ios>` first.

### `Missing workflow template`

The package's `templates/workflows/<target>.yml` file was not found next to the installed package.

### `Git identity is not configured`

Set `user.name` and `user.email` with `git config`, or run interactively to be prompted.

### `Push failed: GitHub rejected the request`

Configure Git Credential Manager and run again. On Windows, Git for Windows 2.29+ bundles it. On macOS, `brew install --cask git-credential-manager`. On Linux, install `git-credential-manager` and run `git config --global credential.helper manager`.

### `Push rejected - the remote has commits that are not present locally`

In a non-interactive run, merge the remote changes yourself and push, using the commands in the message. Interactive runs offer a merge that keeps your local files on conflicts, after you confirm.

### `GitHub CLI (gh) was not found or is not working`

Install `gh` and run `gh auth login`, or add the secrets by hand on the repository's `settings/secrets/actions` page.

### `No .env.signing found. CI builds will be unsigned`

Run `create-bini-app sign <target> --ci-only` for each target, then run `bini-deploy` again.

### Automatic merge failed

The remote and local histories conflict. Resolve the conflicts, commit, and push to the branch yourself; the error message lists the commands.

## License

See the `LICENSE` file in the package.
