# Changelog

One line per change, with the why. Newest first.

## [Unreleased]

### Fixed
- The Google painter paints again on agy 1.6. agy moved `generate_image` out of the helper's own tools into a built-in `image-generator` subagent, and the painter's prompt forbade subagents, so every run answered in text and exited 1 while `subpowers powers` still said ON. The prompt now allows the tool directly or through that one subagent, and the receipt, references and painter model are read from the subagent's conversation. Seen live on 2026-12-28 (agy 1.6.5).
- A run where the helper answers but never reaches the image tool leaves a note at `~/.subpowers/broken-antigravity`. `subpowers powers` shows that painter as BROKEN instead of ON, `subpowers doctor` FAILs it and leaves it out of READY, and `doctor --smoke` rechecks it. The next good paint removes the note. An empty quota or a busy server does not count as broken.
- Google answering "No capacity available" (HTTP 503) now says `busy (capacity)` instead of "the tool may not have been called". Seen live on 2026-12-29.

### Added
- The Google receipt names the route that painted (`direct` or `image-generator subagent`).
- Tests for the subagent route, the BROKEN state in `powers` and `doctor`, and `auto` moving on when Google's helper never paints (26 new checks).

## [0.3.2] - 2026-09-26

### Added
- `subpowers --version` (also `version`, `-v`): prints the version and the git commit, so a bug report can say exactly what ran.
- `docs/diagrams/architecture.md`: one diagram of how an image request flows from your agent to a saved file.
- Tests for `--version`, the first two fixes below, the config opt-out and empty-plan messages (128 cases, up from 108).

### Changed
- One name for the Google painter in every doc: `google`. `antigravity` still works, so nothing breaks.
- One set of measured speeds in the README, SKILL.md and the help (they disagreed).
- README says up top that you need a paid plan and a Mac, instead of 100 lines down.
- README and CONTRIBUTING no longer call reference sets "next" (they shipped in 0.2).

### Fixed
- `subpowers storyboard ... --painter` with no value crashed with `$2: unbound variable`; every storyboard flag now says which one needs a value.
- The unknown-painter error listed `antigravity` and `all`; it now lists the names the README teaches: chatgpt, google, grok, council.
- CONTRIBUTING's pre-PR check skipped `bin/grok-image` and the Python helpers.
- `SUBPOWERS_NO_AUTOUPDATE=1` in `~/.subpowers/config` was ignored (the reader only took painter keys), so a Homebrew-managed codex could only opt out from the shell.
- An empty Google or Grok plan said the image tool "may not have been called" or hinted at a policy refusal. Both now say `dry (quota)`: Google gives the reset time, Grok quotes its reason (e.g. `402 ... usage balance exhausted`). Seen live on 2026-09-26.
- Google's speed range starts at 20 s: a real 1024x1024 run on 2026-09-26 took 20 s, below the old 40 s floor.

## [0.3.1] - 2026-09-25

### Fixed
- Fixes from the Dave and Drey audits: SIGPIPE under pipefail read a logged-in plan as OFF, timeouts on stock macOS, a paid paint is always delivered (exit 5, never painted twice), a dry helper model falls through, a fresh install with no logins exits 0.

### Added
- Stand-in CLIs and an end-to-end test of every painter, in CI on Ubuntu and macOS.

## [0.3] - 2026-09-25

### Added
- Council mode, the image library, `subpowers slideshow`, best-quality defaults, honest plan detection.

## [0.2] - 2026-09-25

### Added
- Grok painter, fan-out, fallback, reference sets, character sheets, storyboards.
