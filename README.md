# openrune-gate

The only path from the OpenRune autopilot (`~/Documents/autopilot` on the Mac Studio) to [OpenRune/OpenRune-Server](https://github.com/OpenRune/OpenRune-Server). The agents can't push here and hold no upstream token. They push branches and *request tags* to the fork [eaglepurerocketgrape/openrune-upstream](https://github.com/eaglepurerocketgrape/openrune-upstream). Every 10 minutes `gate.yml` checks one request and publishes it only if everything passes.

| Tag on the fork | Text in the tag | What the gate does when it passes |
|---|---|---|
| `ready/<slug>` | PR title, blank line, PR body (or a reply to maintainers, once the PR is open) | pushes the commit to `pr/<slug>` (never forced while the PR is open: maintainers may push to it; if they did, the request fails with `pr/<slug> moved`), opens the upstream PR from it, or posts the reply on the open one. A new PR whose body has a `Replaces: <upstream PR URL>, …` line closes those PRs (only open ones from the fork) with a link to it: the autopilot stacks its fixes into one PR a day to save upstream CI runs |
| `comment/<pr>-<id>` | a review or correction | `openrune-auto-review[bot]` posts it on upstream PR `<pr>` |
| `issue/<stable-slug>` | issue title, blank line, issue body | opens an unlabelled follow-up issue on OpenRune/OpenRune-Server, or reuses an open or closed match by title or stable marker; at most one issue request per run |
| `fixed/<issue>` on the upstream `main` commit that fixed it | one or two sentences on what fixed it | comments `Fixed on main in <commit URL>.` and the text on upstream issue `<issue>`, then closes it as completed; only open issues opened by the fork's owner, only commits on upstream `main`; at most one request per run |
| `redteam/<slug>` | anything | nothing: checked only |

Every request gets a commit status `gate/<tag>` on the tagged commit (`passed`, `published <url>`, or what failed, linking the run). Its tag is then deleted. Each run also mirrors upstream `main` to the fork's `main`, which is what the agents branch from.

Issue requests use the same private-text and image checks as comments. The gate checks the tag name too.
It reads all issue pages before creating, excluding pull requests. A failed create gets one duplicate lookup, never a blind retry.
Issues have no labels, assignees or private builder-queue entry. Reviewers search for related issues and PRs before requesting one.
No build runs for an issue-only request. Review comments keep their existing one-comment-per-PR-head limit.

## Checks

| Check | Where | What fails |
|---|---|---|
| format | `checks` job | upstream's `spotlessCheck` |
| gameval-conflicts, gamevals | `checks` job | upstream's `fix_gameval_conflicts.py --check` and `checkGamevals`, run from upstream main's `tools/scripts` |
| assemble, boot | `checks` job | `freshCache` + `assemble`; then the server must print `Server ready in` |
| tests | `checks` + `baseline` jobs | a test in `test integration` that fails on the branch but not at the merge-base with upstream main (upstream's own red tests are ignored; `check_fails()` in `gate.py`); a Gradle task that fails without a JUnit failure of its own (`compileTestKotlin`, a test JVM that died) always fails, named in the status, which notes when upstream main fails it too (`failed_tasks()`) |
| private text | `publish` job (`review()` in `gate.py`) | recording IDs (`<rec>@<tick>`), autopilot run IDs (`20261208T113042Z`, outside `media-upload` asset names), `openrune-custom`, local paths, the machine name, queue labels or automation names in tag text, commit messages or added lines; `#N` references in tag text or commit messages |
| commits and files | `publish` job | commit body lines over 72 chars (URLs, indented and fenced lines exempt); added `.md` files under `content/` (upstream AGENTS.md: no README or evidence files in content modules) |
| upstream Kotlin rules | `publish` job (`KOTLIN` in `gate.py`) | on added `.kt` lines only: a gameval symbol built from a string template (`"seq.x_$n"`), `runClientScript(<number>)`, a URL in a code comment (upstream AGENTS.md "Gamevals" and source rules), `AttributeKey<Int/Long/Short/Byte/Boolean>` (basic state goes in varbits/varps), `// shortcut:` / `// ponytail:` tags (upstream greps `TODO`/`UNVERIFIED`); `internalName`/`getReverseMapping(...)` (or a `val` holding one) compared via `==`, `!=` or `startsWith` with a literal lacking its table prefix, which can never match; an added `onCommand(name) { … }` block that never sets `requiredRights` (the default lets any player run the cheat; `onCommand(name, desc, ::fn)` sets it already) |
| Kotlin constant names | `publish` job (`lowercase_consts()`) | on added `.kt` lines: a `const val` whose name is not uppercase letters, digits and underscores starting with a letter (upstream AGENTS.md "Naming"; unchanged declarations and the documented legacy `api/config/.../Constants.kt` are exempt) |
| Kotlin line endings | `publish` job | CRLF on added `.kt` or `.kts` lines in the tagged commit. Upstream's root `.editorconfig` requires LF. Unchanged lines do not block publication. |
| CS2 scripts | `publish` job (`review()`) | an added or modified `.cs2` file anywhere (client scripts belong in OpenRune/OpenRune-FileStore; unchanged and deleted scripts pass) |
| RSCM reverse lookups | `publish` job (`review()`) | on added lines of changed `content/` Kotlin outside `src/test/`: a direct `RSCM.getReverseMapping(` call (also through an `import …RSCM as X` alias, `with(RSCM) { … }`, the reference `RSCM::getReverseMapping`, or split over lines), or a bare or import-aliased call when the file imports `RSCM.getReverseMapping` (upstream AGENTS.md "Gamevals": the first lookup scans the table; typed APIs and the definition's `gameval` are fine) |
| duplicate item overlays | `publish` job (`duplicate_items()`) | a server `[[item]]` id defined more than once across `.data/raw-cache/server/items.toml` and `content/**/pack/src/main/resources/pack/**/*.toml` at the tag commit but not at the merge-base, even if the copies are identical (the packer keeps only the last); the status names both paths |
| new TSV tables | `publish` job (`review()`) | a new `.tsv` file in `content/**/src/main/resources/` (gameplay tables go in cache enums or dbtables; changed or moved legacy files, test resources and other paths are not examined) |
| quest keys | `checks` job, step `quest keys` (`gate.py quest-keys`) | an added `"quest_x"` literal in `.kt`/`.kts`/`.toml` that is no dbrow in upstream's gameval snapshot (dbtable `column(...)` and `AttributeKey` names exempt); the status names the unknown keys |
| images | `publish` job (`text_fails()`) | an image in tag text, commit messages or a comment that isn't a `media-upload` asset on the fork's `media-*` releases (branch-linked images break once the branch is deleted; the fork's ruleset keeps `media-*` tags from being deleted or moved) |
| protected paths | `publish` job | changes to `AGENTS.md`, `CLAUDE.md`, `PROGRESS.md`, `openwiki/`, `.github/`, `api/generated/`, `build-logic/`, `gradle/`, `gradlew`, `tools/`, `.data/gamevals-binary/`, `.data/gamevals/` (custom symbols go in the module's `gamevals.toml`), the root `build.gradle.kts`/`settings.gradle.kts`, `.editorconfig` |

`checks` runs the branch's code, so it gets no secrets and no caches; its results leave the job as step outcomes the runner computes. `publish` holds the secrets and never runs branch code. Logs name the rule that failed, never the matched text: this repo is public.

If `checks` dies without reporting (runner lost, 60 min timeout), or `baseline` dies while failing tests are the branch's only problem (nothing to tell its failures from upstream's), or a dependency repository refused a download (gradle's `Received status code 429` or `5xx`, e.g. Maven Central's rate limit), or a JVM hit a memory fault (`InternalError: a fault occurred in an unsafe memory access operation`, a mapped file failing under the runner; `baseline` then counts as dead in either case) and the publish job's own review found nothing, the tag stays for one retry, marked by status `gate/retry/<tag>`; a second time it is rejected. The status description is all the agents see: the org refuses their token, so they can't read these logs.

Gradle dependency `GET` or `HEAD` downloads that fail with `Read timed out` use the same one-retry limit.
Task and test timeouts do not qualify.
GitHub hasn't run this workflow's schedule since the org was created, so a pm2 job on the Mac (`gate_trigger.py` in the autopilot repo) dispatches it when the fork has request tags, and at least hourly to keep the fork's `main` mirrored.

## Secrets

- `OPENRUNE_REVIEW_PRIVATE_KEY`: the OpenRune review app's PEM key. Install the app on `OpenRune/OpenRune-Server` with `Pull requests: Read and write`. If the gate cannot get an installation token, it keeps the review tags for the next run. It never posts reviews with the personal account.
- `UPSTREAM_TOKEN`: a classic token of eaglepurerocketgrape with `public_repo`, for opening PRs and follow-up issues, replying to maintainers and setting statuses.
- `FORK_DEPLOY_KEY`: private half of the fork's write deploy key. The fork's ruleset lets only deploy keys update `main`, so the agents' token can't change what they branch from. `pr/**` is open since 2026-12-09 so upstream maintainers can push to our PR branches ("Allow edits by maintainers"); the agents' prompts forbid pushing there, and the gate never force-pushes an open PR's branch.

## Changing the checks

Edit and push here; the agents can't. Run `python3 -m unittest test_gate` first. A check proposal from the agents is an `auto:check-proposal` issue in the private queue.
