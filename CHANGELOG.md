# Changelog

All notable changes to `haunt`. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [SemVer](https://semver.org/). Everything before 1.0 is alpha: the ledger format, the flags and the key bindings can change.

## [0.1.0-alpha.1] - 2026-12-28

First public alpha, on the day after [Blood](https://blood-lang.org) 0.0.25 shipped.

### Added
- `haunt due`: what to recheck, ranked by urgency, with a 14-day histogram. `--json` for agents, `-q` for scripts (exit 10 when something is due).
- `haunt`: a live terminal dashboard (`pkg/tui`): ticking clock, `j/k` move, `d` done, `u` undo, `s`/`S`/`w` snooze, `t` filter by tag, recently cleared loops, toasts.
- `haunt add` with `--in 3d`, `--on 2026-12-29 | today | tomorrow`, `--tag`, `--note`.
- `haunt done`, `undo`, `snooze`, `rm`, `list`, `stats`, `path`.
- `haunt import FILE --under TEXT`: bullets under a markdown heading become loops; `**Title:** rest` splits into title and note; repeats are skipped.
- The package is capped to `Clock`, `Env`, `Fs`, `Stdio`: the compiler refuses network or subprocess access.
- 50 tests with no mocks: property tests with shrinking in Blood's VM, the whole CLI through `run()` on `MemFs` / `Env.Test` / `Clock.Test` / `Stdio.Capture`, and the dashboard drawn headlessly.

### Fixed before release
- `import` trapped on any bullet containing an em dash, accent or non-Latin text: two helpers sliced `str` at every byte offset instead of comparing bytes.
- `parse_duration(format_duration(x))` failed on every two-unit duration because of the space between units. The property test found it on its first run and shrank the input from `25d 12h 19m 4s` to `1m 1s`.
- Durations over about 146 000 years, and `--on` dates outside 1970–2200, overflowed `i64` nanoseconds and trapped; they are usage errors now.
- The dashboard cursor jumped to a different loop after a snooze re-sorted the list; selection now follows the loop id.
- A hand-edited ledger without `next_id` minted duplicate ids; `load` now raises `next_id` past every existing id.
- Empty `HAUNT_DB`, `XDG_DATA_HOME` or `HOME` were treated as set.
- `haunt done 1 1` reported the second `1` as missing and exited 1; ids are de-duplicated.

[0.1.0-alpha.1]: https://github.com/notvsus/haunt/releases/tag/v0.1.0-alpha.1