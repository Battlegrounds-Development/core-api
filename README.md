# core-api (archived)

> **Archived, but kept on purpose.** This repo is read-only for now. Don't build against the code here; it stopped syncing on 2026-09-15 and is out of date.
> The current API lives in [`core/core-api`](https://github.com/Battlegrounds-Development/core/tree/main/core-api) and is published as `me.remag501:core-api` to GitHub Packages.

## What this repo was for

BGS Core used to be **private** while plugins needed a **public** API to compile against. This repo was that public copy of the API:

```
core (private)  --push to main-->  api-sync.yml  --git subtree split + force push-->  core-api (public)
```

- `core/.github/workflows/api-sync.yml` ran on every push to core's `main` that touched `src/main/java/me/remag501/core/api/**`.
- It ran `git subtree split` on that folder and **force-pushed** the result to this repo's `main`, using a personal access token stored in core as the `API_SYNC_TOKEN` secret.
- Plugins were then built locally against it through a combined Maven POM. Both the workflow and the local build were retired in core's Gradle migration (`build!: migrate to Gradle with a published core-api module`).

## Why it is archived

Core is now **public** and in this org, so there's nothing left to hide. Core is a Gradle multi-project:

| Module | Output |
|---|---|
| `core-api` | `me.remag501:core-api:<version>` on GitHub Packages (what plugins `compileOnly`) |
| `core-plugin` | `BGSCore-<version>.jar` on GitHub Releases (what servers install) |

A release tag on core (`vX.Y.Z`) publishes both. Nothing has to be copied to another repo, and no cross-repo token is needed.

## Bringing it back

If core goes private again, or the API should get its own repo and release cycle, unarchive this repo (**Settings → Unarchive**) and pick one option:

1. **Mirror again (core private).** Restore a sync workflow in core with these changes compared with the old one:
   - The source path is now `core-api/src/main/java/me/remag501/core/api`.
   - Use a fine-grained token or a GitHub App limited to `contents: write` on this repo only, not a classic PAT.
   - Push a normal fast-forward commit, not `--force`, so this repo's history survives.
   - Have the sync tag this repo with the same `vX.Y.Z` as core, and publish `me.remag501:core-api` from here with build-logic's `release.yml@v2` (`publish: true`).
2. **Own the API here.** Move the `core-api` Gradle module into this repo, release it with build-logic's `ci.yml` and `release.yml`, and have core depend on `me.remag501:core-api` like any other plugin.

Either way, plugins keep the same dependency coordinates (`me.remag501:core-api`), so no plugin needs to change.
