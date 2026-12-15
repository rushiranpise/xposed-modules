# Xposed Modules Directory

> Mega collection of Xposed & LSPosed modules of all time — updated daily.

A curated, automatically-maintained directory of **Xposed / LSPosed module repositories**. It is built from GitHub data every day by a GitHub Actions workflow and published to GitHub Pages.

**Live site:** <https://rushiranpise.github.io/xposed-modules/>

## What this repo does

Two things run automatically in [GitHub Actions](https://github.com/rushiranpise/xposed-modules/actions) (daily at 03:00 UTC, plus on every push and manual trigger):

1. **Discover & verify** — [`scripts/find-repos.js`](scripts/find-repos.js) crawls GitHub and produces the curated list in [`data/repos.json`](data/repos.json).
2. **Build & deploy** — [`scripts/build-site.js`](scripts/build-site.js) renders the static site from that data into [`site/index.html`](site/index.html), which is deployed to GitHub Pages.

Only **new** modules are added on each run — already-known repos are never duplicated, so the list grows over time instead of churning.

## Where the list comes from

Modules are collected from two sources:

### 1. The official LSPosed module repository

The [`Xposed-Modules-Repo`](https://github.com/Xposed-Modules-Repo) GitHub org — the same curated data that powers [modules.lsposed.org](https://modules.lsposed.org/). Every repo there is a module entry:

- the repo name is the module's **package id**
- `SUMMARY` holds the module name
- `SOURCE_URL` points to the real source repository
- `SCOPE` lists the packages the module hooks

These are tagged **Official** on the site. Search-found repos whose package id matches an official entry inherit the official badge too.

### 2. GitHub search + verification

GitHub search finds modules that are **not** in the official repository. Every candidate is verified as a real module by probing for the marker files Xposed/LSPosed actually require in the source:

| Marker | Meaning |
| --- | --- |
| `xposed_init` | classic Xposed entry point |
| `module.prop` | LSPosed module properties |
| `module.json` | LSPosed module repo format |
| `META-INF/xposed/java_init.list` | libxposed Java entry point |
| `META-INF/xposed/native_init.list` | libxposed native entry point |
| `META-INF/xposed/module.prop` | libxposed module properties |

Marker paths are probed via `raw.githubusercontent.com` (free - does not count against API rate limits). When `GITHUB_TOKEN` is set (the workflow passes it automatically), candidates that miss every probe get a full git-tree scan, which catches modules with unusual directory layouts. A candidate whose git tree has no source files (release-only repo), or a watched repo, is checked against its release APK's ZIP entries, so APK-only modules can be verified without source.

The repository queries cover English, Chinese and Korean descriptions and READMEs, `Vector module` descriptions, `Vector or LSPosed` READMEs, plus the `xposed-module`, `lsposed-module`, `lsposed`, `libxposed`, `xposed`, `xposedmodule`, `lspatch` and `edxposed` topics.

Code search returns a trimmed repository record without stars, topics or dates. When repository search also finds the same repo, the full record wins; when only the trimmed one is present, the fields are kept from the stored entry.

GitHub caps one search at 1,000 results (10 pages of 100). When a query matches more, the collector reads the rest in star bands: first `stars:0..N-1` for everything below the lowest star count it saw, then `stars:N` for the unread repos at that boundary value. Each band is its own query, so each gets its own 1,000-result budget and low-star modules are not lost. A band that is still over the cap is split again by the same rule.

A single star value cannot be split by stars. When such a band is still over the cap (the zero-star bucket of a broad query is often larger than 1,000 repos), it is split by creation date instead: `created:...` before and after the median creation date of the repos already read. One half may still be over the cap and is split again.

The search also scans GitHub code for `filename:xposed_init`, `filename:java_init.list` and `filename:native_init.list`, and for repos that declare `io.github.libxposed:api` or `io.github.libxposed:annotations` in their build files. That finds modules whose repository descriptions never mention Xposed, including modern libxposed modules. A filename hit is a marker file; a dependency hit is only a lead, so it still goes through marker probing. The pass needs `GITHUB_TOKEN`, skips forks, and can be turned off with `--no-code-search`.

GitHub caps one code search at 1,000 results (10 pages of 100). When a code query matches more, the collector splits it by file size in bytes (`size:...`): file size is the only code-search filter that can separate files with the same path. Each size band is its own query, so each gets its own 1,000-result budget. A band that is still over the cap is split in half again. A single file size that is still over the cap cannot be split further, and the log reports the cut tail.

[`data/watchlist.json`](data/watchlist.json) is a small curated list for repos that search misses, or that ship only APKs and have no source for the marker probes. They go through the same verification as every other candidate.

Search-found repos do not have a package id in their name, unlike the official org. The collector reads the real id from the release APK's binary `AndroidManifest.xml` using HTTP range requests: it fetches the ZIP central directory and that one manifest entry, so only a few KB are read instead of the whole APK. Official entries are probed too, because a repo name can differ in case from the installed package; `org_repo` remains the fallback when no APK is available. The result is stored as `package` and reused forever; APKs whose manifest cannot be read are retried after `--package-retry-days` (7 by default), and a changed or missing release asset is retried immediately.

Entries that resolve to the same package id are merged into one card. The merge keeps the real GitHub repository (owner, stars, avatar), fills in the official summary, scope and repository data, and uses the newest release that ships an APK, so a module found by both sources is not listed twice.

Candidates that fail verification go into `data/ignored.json` so they are not re-checked on every run (the file is generated, not committed).

## Current stats

Stats are computed live from [`data/repos.json`](data/repos.json) on each build:

- **1,622** verified modules
- ~934 from the official LSPosed repo, ~688 discovered via search
- **149** archived, the rest active
- **141** declare a libxposed `targetApi` level (e.g. 102, 93) — filterable on the site

## The site

The site features:

- **Filters**: All / Official / Unofficial · Active / Archived · libxposed API level (102+, 93+, no info)
- **Sorting**: updated · stars · name · release · added
- **Cards**: avatar, owner · package id, description, version + libxposed API + released date, tags, stars, badges
- **Download**: links the newest release that actually ships an `.apk` (releases with only zips/tarballs fall back to a "View release" link)
- **Search** across names, owners, and package ids
- Responsive layout for phones and desktops

The GitHub Actions workflow also builds a companion **Xposed Store** Android app's data source — the app fetches `data/repos.json` directly from this repo.

## Running locally

Requires Node.js 18+.

```bash
# 1. Crawl & update the module list (needs a GITHUB_TOKEN for full scans)
GITHUB_TOKEN=your_token node scripts/find-repos.js

# 2. Build the site
node scripts/build-site.js
```

`find-repos.js` accepts options:

```
node scripts/find-repos.js [--max-pages N] [--delay MS] [--queries "q1|q2"]
                            [--no-org] [--ignore-ttl-days N] [--release-ttl-days N]
                            [--api-scan N] [--package-retry-days N] [--no-package-scan]
                            [--code-pages N] [--no-code-search] [--no-date-split]
```

- `--no-org` — skip the official org crawl
- `--ignore-ttl-days` — days before a failed candidate is re-checked (default: 30)
- `--release-ttl-days` - days before a cached release is refreshed (default: 0; checks every run)
- `--api-scan N` — re-scan module API metadata for `N` repos per run
- `--package-retry-days` — days before an unreadable APK manifest is probed again (default: 7)
- `--no-package-scan` — skip the APK manifest pass
- `--code-pages N` - maximum pages to read per code search query (default: 10). Queries over 900 results are split by file size so each band fits under the 1,000-result cap.
- `--no-code-search` — skip the code search pass
- `--no-date-split` — skip the created-date split, to measure the star bands alone
- `--queries` — override the default GitHub search queries

Releases that ship no APK, and entries with no release at all, are checked again on every run instead of being cached for the TTL. A failed release request is retried once in the same run, so a module published since the last run is picked up the next day. If the API rate limit stops the release pass, the least recently checked entries go first, so the zero-star tail rotates in instead of being skipped on every run.

## Data format

[`data/repos.json`](data/repos.json) is a plain JSON array of module objects. Key fields:

| Field | Description |
| --- | --- |
| `full_name` / `html_url` | repository identity |
| `description`, `language`, `topics` | repo metadata |
| `stargazers_count`, `forks_count` | popularity |
| `archived` | whether the repo is archived |
| `owner` | owner login + avatar url |
| `pushed_at`, `updated_at`, `created_at` | activity timestamps |
| `verified` | true once marker verification passed |
| `source` | `lsposed-repo`, `search`, or `lsposed-repo+search` |
| `marker` | which marker was found (`xposed_init` / `module.prop` / `module.json`) |
| `scope` | package ids the module hooks |
| `package` | package id; official entries imply it from `org_repo`, search entries get it from the release APK manifest |
| `package_checked_at` | when an APK manifest could not be read; retried after `--package-retry-days` |
| `added_at` | when this repo was first added to the list |
| `metadata` | parsed `module.prop` info: name, version, versionCode, author, `minApi`, `targetApi` |
| `release` | newest APK-bearing release: tag, name, `published_at`, `html_url`, `apk_url` |

## Contributing

Spot a module that should be here? It will be picked up automatically by the daily search. Want it excluded? Add the repo's package id to the ignored list in the crawler. Found a bug? Open an issue.

## License

This repository contains **data only** — repo metadata fetched from the GitHub API. All module code belongs to its respective authors; the directory itself is just an index.
