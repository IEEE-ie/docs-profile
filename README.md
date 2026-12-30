# Technical Writing Portfolio

Hi👋, I'm IEEE-ie, a computer science student👩‍🎓 learning technical writing for software documentation.

This portfolio collects my documentation samples, style reviews, and before/after rewrites.

## Before & After: Applying the Microsoft Style Guide

I reviewed a project README against the [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice) and revised three sentences.

| Before | After | Why |
| --- | --- | --- |
| `After an order is completed, both users can leave a star rating and earn points.` | `Both users can leave a star rating and earn points after the order is completed.` | I moved the clause to the end so the sentence starts with the actor (Both users), matching the other bullets. |
| `Users can describe what they want to learn in natural language and get matching skills.` | `Users can describe what they want to learn in natural language to get matching skills.` | I replaced "and" with "to" to show purpose, which makes the logic clearer and more direct. |
| `Authorization: Bearer {userId}` | `Authorization: Bearer {token}` | I checked `AuthInterceptor.java` and `TokenUtil.java` and found that the header expects a signed `token`, not a `userId`. |

## Before & After: Open-Source README (spotify-cli-linux)

| Before | After | Why |
| --- | --- | --- |
| **hint #1**: if you encounter problems during installation, try to call command with `sudo` | If installation fails, run the command with `sudo`. | I shortened the condition and started with a verb, following "Revise weak writing" and "Be brief". |
| **hint #2**: if you still have problems (e.g. with resolving project dependencies), try to call `pip3` instead of `pip` | If the problem persists, use `pip3` instead of `pip`. | I replaced "recall" with "use" to state the action accurately and keep the wording clear. |
| if you don't use any parameters, you'll enter the shell mode, where you'll be able to use all commands mentioned above | Run `spotifycli` without parameters to enter shell mode and use all commands listed above. | I cut the sentence from 21 words to 14 without losing the shell mode step, following "Be brief" and "Get to the point fast". |

## Open-Source Contributions

### PR #26: Document the port 18080 conflict fix (`manor-os/manor-ai`)

[Pull request #26](https://github.com/manor-os/manor-ai/pull/26) · [Issue #12](https://github.com/manor-os/manor-ai/issues/12) · Status: Open

**Problem:** New users following the Quickstart could not tell whether a page that failed to load at `http://localhost:18080` was caused by a port conflict, how to confirm it, or which settings to update after changing the port.

**What I added** to `docs-site/docs/troubleshooting.md` and its Chinese counterpart `docs-site/i18n/zh-Hans/docusaurus-plugin-content-docs/current/troubleshooting.md`:
- Confirmation steps: `docker compose ps`, `docker compose logs --tail=100 manor-web manor-api`, and OS-level port checks (`netstat -ano | findstr :18080` on Windows, `lsof -i :18080` on macOS/Linux).
- The fix: change the host side of the `manor-web` mapping in `docker-compose.yml` (`"18080:80"` to `"18081:80"`), then align `APP_URL` and `CORS_ALLOWED_ORIGINS` in `.env` with the new port.
- The matching Chinese section, using the explicit anchor `{#port-18080-is-already-in-use}` to match the English heading and linking to the existing Chinese `Compose 网络冲突` section, as suggested by the reviewer.
- A note distinguishing this from the `MANOR_DOCKER_NETWORK_PREFIX` subnet conflict, so readers do not mix up the two cases.

**Verification:** Ran `cd docs-site && npm ci && npm run build`; both the English and `zh-Hans` documentation sites built successfully (re-verified with a full build after adding the Chinese section). The English commit was approved by the reviewer.

### PR #32: Add a troubleshooting guide (`poaspergillus/soroban-events`)

[Pull request #32](https://github.com/poaspergillus/soroban-events/pull/32) · [Issue #5](https://github.com/poaspergillus/soroban-events/issues/5) · Status: Merged

**Problem:** The README described features but had no troubleshooting section, so operators had to read `src/` to interpret RPC and runtime errors.

**What I added** in `docs/TROUBLESHOOTING.md`: seven entries, each with symptom, likely cause, what the library already does, and what to change. Every claim cites a file and function in `src/streamer.js`, `src/store.js`, or `src/checkpoint-file.js`. Added a link from `README.md`.

**Verification:** Checked each claim against the cited source files; no credentials or production data in examples.

### PR #100: Show the full coverage range in the API table (`mertkayacs/jevalt`)

[Pull request #100](https://github.com/mertkayacs/jevalt/pull/100) · [Issue #96](https://github.com/mertkayacs/jevalt/issues/96) · Status: Merged

**Problem:** The `coverage` row lists only `0.8`, `0.9`, and `0.95` in its Values column, so the table can make valid values such as `0.85` look unsupported.

**What I changed** in `docs/api.md`: `Values` cell to `number from 0 to 1`; fitted levels as examples in the explanation; a short example showing that a request for `0.85` can return `coverage: 0.9` when that is the next fitted level.

**Verification:** Checked `docs/api.md` against `src/jevalt/engine.py` (`0.0 <= coverage <= 1.0`, `level = next((l for l in fitted if l >= coverage), None)`); `test (3.11)` and `test (3.13)` completed success. `mkdocs build --strict` not run locally.

### PR #1734: Correct uninstall PATH behavior in README (`martin-francois/symphony-trello`)

[Pull request #1734](https://github.com/martin-francois/symphony-trello/pull/1734) · [Issue #1641](https://github.com/martin-francois/symphony-trello/issues/1641) · [Merged via #1737](https://github.com/martin-francois/symphony-trello/pull/1737)

**Problem:** The README lists "any PATH entry you accepted during install" among the things that stay. `uninstall.sh` removes the block that the installer added to the shell profiles.

**What I changed** in `README.md`: Removed `any PATH entry you accepted during install` from the preserved list; on Linux and macOS, `uninstall.sh` removes the `PATH` block that the installer added, and `uninstall.ps1` has no such step, so on Windows the user `PATH` entry does stay.

**Verification:** Checked the text against issue #1641 and the cited `README.md` and `uninstall.sh`. Documentation lint was not run locally; the maintainer ran `markdownlint-cli2` on #1737 (218 files, 0 issues) and folded #1734 into #1737 with the original commit author preserved (`f08f60d9`, `IEEE-ie`); #1737 was merged into `main`.

### PR #924: Correct top_k_threshold block-processing docs (`lrvx/lrvx`)

[Pull request #924](https://github.com/lrvx/lrvx/pull/924) · [Issue #895](https://github.com/lrvx/lrvx/issues/895) · Status: Merged

**Problem:** `docs/how-to/rolling-thresholds.md` says `lrvx.rolling.top_k_threshold` "collapses the same computation to a single vectorized `np.partition` call along the window axis", and the module docstring in `python/lrvx/rolling.py` says "keeps the work in one BLAS-style call". Both are outdated: the implementation processes windows in blocks. The "Performance" section and the docstring also contain stale timing claims and a reference to `bench/rolling_top_k.py`, which does not exist.

**What I changed** in `docs/how-to/rolling-thresholds.md` and `python/lrvx/rolling.py`: the windows are processed in blocks with a vectorized `np.partition`, because `np.partition` copies its input and one call for all windows would need `(n - window) * window` numbers in memory. Replaced the "Performance" table and paragraph with the maintainer's measured comparison, and removed the stale timing claims and `bench/rolling_top_k.py` reference from both docstrings.

**Verification:** Maintainer `eeiaao` confirmed `the numbers and the texts are right now`, confirmed `bench/rolling_top_k.py` does not exist and this page is not part of `docs/llms-full.txt`; CI passed (24 success, 2 skipped) and the PR was merged. Benchmark and `docs/llms-full.txt` regeneration not run locally.

