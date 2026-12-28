# haunt

[![ci](https://github.com/notvsus/haunt/actions/workflows/ci.yml/badge.svg)](https://github.com/notvsus/haunt/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/notvsus/haunt?include_prereleases&label=release)](https://github.com/notvsus/haunt/releases)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**The open loops that haunt you.** A tiny, instant tracker for everything you promised to
recheck — a pairing that might have broken, a deadline, a question nobody answered — written in
[Blood](https://blood-lang.org), the pre-alpha systems language with typed effects.

`haunt due` answers one question, *what should I recheck now?*, in under a millisecond.
`haunt` with no arguments opens a live terminal dashboard.

**Status: alpha** ([0.1.0-alpha.1](../../releases/tag/v0.1.0-alpha.1)). Blood itself is pre-alpha
with no backward compatibility before 1.0, and `haunt` pins 0.0.25. Expect the ledger format,
the flags and the keys to change before 1.0. Landing page: **https://notvsus.github.io/haunt/**

![haunt dashboard](docs/haunt-tui.png)

![haunt due](docs/haunt-due.png)

## Why

If you work with agents, you already have open loops: every session ends with "unverified",
"recheck before relying on it", "unfinished". Those live as prose in notes, and prose does not
nag. `haunt` turns them into a ledger with due dates, so the next session starts with the list
of what to look at, sorted by how overdue it is, and `haunt done` clears it the moment it is
verified.

## Install

Prebuilt Linux x86-64 binary from the [release](../../releases/tag/v0.1.0-alpha.1) (needs an
Intel Haswell / AMD Zen or newer, like Blood itself):

```sh
curl -fsSL https://github.com/notvsus/haunt/releases/download/v0.1.0-alpha.1/haunt -o ~/.local/bin/haunt
chmod +x ~/.local/bin/haunt
sha256sum ~/.local/bin/haunt   # compare with SHA256SUMS.txt on the release
haunt --version
```

Or from source with the [Blood toolchain](https://github.com/anomalyco/blood) (0.0.25) and
Clang 16+ (no sudo needed: any Clang 16+ on `$PATH` does):

```sh
blood pkg lock && blood test && blood build -o haunt
```

The ledger is one JSON file, `$HAUNT_DB` or `~/.local/share/haunt/ledger.json`. Nothing else is
written, nothing talks to the network, nothing spawns a process: the package manifest says so
(`caps: [.Clock, .Env, .Fs, .Stdio]`) and the compiler enforces it.

## Use

```
haunt add "Garden sensors: laptop receiver sync unverified" --in 2d --tag garden-sensors --note "The spare drive must boot first"
haunt add "Passport renewal opens" --on tomorrow --tag admin
haunt due                 # what to recheck within a week, most overdue first
haunt due --json          # the same, for scripts and agents
haunt due -q              # exit 10 when anything is due, 0 when clear
haunt done 3 4            # resolved
haunt snooze 7 3d         # look again in three days
haunt undo 4              # reopened by mistake
haunt list --done         # everything, including cleared
haunt stats               # counts, and a bar per tag
haunt import notes.md     # bullets under a heading become loops
haunt                     # the live dashboard (on a terminal)
```

Durations are `3d`, `12h`, `90m`, `2w`, `45s`, or a run of them: `3d12h`. Dates are
`2026-12-29`, `today` or `tomorrow` (a date comes due at 09:00 local).

In the dashboard: `↑↓` or `j k` move, `d` done, `u` undo, `s` / `S` / `w` snooze 1d / 3d / 1w,
`t` filter by tag, `r` refresh, `q` quit. It ticks every second and saves on every change.

### Bring your existing notes

`haunt import` reads the bullets under any markdown heading, so a section like this:

```markdown
## Open questions (recheck current state)
- **Garden sensors:** Firmware was flashed on the 20th. The guest network is still unverified.
- **Library:** the renewal went through, but the new due date is still unconfirmed.
```

becomes loops titled `Garden sensors` and `Library`, tagged `garden-sensors` and `library`, with the
rest as the note. Re-running skips titles that are already open. `--dry-run` shows what it
would do.

## Written in Blood, around effects

Blood functions list the services they use in `needs { .. }`, and a test replaces them with
`provide { .. }`. There are no mocks, no trait indirection, no dependency injection framework:
the compiler resolves the service call at compile time.

This is `store.blood`, the only file in the package that knows the disk exists:

```blood
/// Reads the ledger, or starts a fresh one when the file does not exist yet.
pub fn load() -> Ledger needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, std.json.Bad, std.Malformed, Usage } {
    let path = ledger_path()?
    if !std.sys.Fs.exists(path)? { return new_ledger() }
    let led = std.json.decode<Ledger>(std.sys.Fs.read_text(path)?)?
    repair_ids(mut led)
    led
}

/// Writes the ledger atomically: a crash mid-write leaves the old file intact.
pub fn save(led: Ledger) needs { std.sys.Fs, std.sys.Env } fails { std.sys.IoError, Usage } {
    let path = ledger_path()?
    let parent = std.path.parent(path) ?? "."
    if !std.sys.Fs.exists(parent)? { std.sys.Fs.make_dir_all(parent)? }
    std.sys.Fs.write_atomic(path, std.bytes.of_str(std.json.encode(led)))?
}
```

And this is a test of it. One `provide` line swaps the file system for an in-memory one, the
environment for a fake one and the clock for one that starts at the epoch and only moves when
told to. The code under test is the production code.

```blood
test "the clock is an input: a loop becomes due when time passes" {
    provide { std.sys.MemFs, std.sys.Env.Test, std.sys.Clock.Test } {
        std.sys.Env.Test.set("HAUNT_DB", "/ledger.json")
        let led = new_ledger()
        let _ = add(mut led, Draft { title: "Recheck the domain", tag: "home", note: "", source: "" }, 0, 2 * HOUR)
        save(led)?
        let now = std.sys.Clock.wall().ns
        assert due(load()?, now, 0, "").len() == 0
        std.sys.Clock.Test.advance(std.time.seconds(2 * 3600))
        assert due(load()?, std.sys.Clock.wall().ns, 0, "").len() == 1
    }
}
```

Every world-touching function says so, and nothing else can touch the world:

| Function | `needs` | For |
|---|---|---|
| `store.load`, `store.save` | `Fs`, `Env` | the ledger file and `$HAUNT_DB` |
| `format.end_of_today`, `local_morning` | `Clock` | the local time zone |
| `main.run` and the `cmd_*` handlers | `Fs`, `Env`, `Stdio`, `Clock` | one command end to end |
| `tui.step`, `tui.live_frame` | `Fs`, `Env`, `Clock` | applying a key and saving; one snapshot of "now" per frame |
| everything in `haunt.blood`, `cli.blood`, `render.blood`, `tui.apply`, `tui.draw` | — | pure |

The dashboard follows the same rule: `apply` is the only place state changes and uses no
services; `draw` is a pure function of the state and a `Frame` (a snapshot of the clock), so the
headless `tui.TestApp` can draw a screen and assert on its text without a terminal.

## Testing

`blood test` runs 50 tests, 0 lint findings:

- **Property tests in a VM, with shrinking.** This one found a real bug on its first run:

  ```blood
  test "formatting loses less than a day and is idempotent" (seed: u64, mut random: std.Tape) {
      let d = random.pick(30)
      let h = random.pick(24)
      ...
      let back = parse_duration(format_duration(ns))?
      assert back <= ns
      assert ns - back < DAY
      assert format_duration(back) == format_duration(ns)
  }
  ```

  `parse_duration` did not accept the space in `3w 4d`. The runner reported
  `shrink: 29/192 probes`, `reduced: ... _0_0_1_1`, and the fix was one line.

- **The whole CLI through `run()`** with `MemFs`, `Env.Test`, `Clock.Test` and
  `Stdio.Capture`: add, due, done, undo, snooze, rm, list, stats, import, `--json`, exit codes,
  and a corrupted ledger failing with a message instead of a crash.
- **The dashboard** drawn into memory: rows, histogram, details panel, key hints, the done
  button emitting `Done`, the cleared section, the empty state, the cursor following a loop
  that a snooze moves down the list.
- **The edge cases a pre-release review found**: import with em dashes, accents and Japanese;
  durations over a hundred years and dates outside 1970–2200 refused as usage errors instead
  of trapping; hand-edited ledgers repaired; adjacent matching headings; de-duplicated ids.
  See [CHANGELOG.md](CHANGELOG.md).

## Performance

| | |
|---|---|
| `haunt due` end to end (100 runs, Linux x86-64) | **0.98 ms** |
| `python3 -c pass` on the same machine | 18.7 ms |
| Binary | 1.4 MB |
| `blood check` after a one-line change | ~0.4 s |

## Ledger format

```json
{
  "version": 1,
  "next_id": 14,
  "loops": [
    {
      "id": "3",
      "title": "Invoice #2042 paid?",
      "tag": "admin",
      "note": "Net-15 was the 27th. If unpaid, send the reminder.",
      "source": "cli",
      "created_ns": 1798464100000000000,
      "due_ns": 1798428600000000000,
      "snoozes": 0,
      "done_ns": null
    }
  ]
}
```

Ids are short base-36 counters (`1`…`9`, `a`…`z`, `10`…). Unknown fields are ignored on read,
so the format can grow; a ledger missing `next_id` is repaired on load.

## Exit codes

`0` success · `1` nothing to act on or an I/O error · `2` usage · `10` `haunt due -q` when
something is due.

## Layout

| File | |
|---|---|
| `haunt.blood` | the pure core: `Loop`, `Ledger`, ranking, buckets, stats, markdown import |
| `format.blood` | durations, relative time, civil dates, text width |
| `cli.blood` | the argument grammar as a `Command` value |
| `store.blood` | the ledger as a file (`needs { Fs, Env }`) |
| `render.blood` | the `due` / `list` / `stats` screens as strings, with or without color |
| `tui_app.blood` | the live dashboard: `apply`, `on_key`, `draw` |
| `main.blood` | `main`, `dispatch`, and one handler per command |
| `*_tests.blood` | 50 tests, no mocks |
| `docs/` | screenshots and the GitHub Pages site |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and feature requests through GitHub issues.

## License

MIT