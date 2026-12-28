# Contributing

`haunt` is a small Blood package and meant to stay small. Before changing code, read
`blood guide effects`, `blood guide testing` and the `references/traps.md` of the Blood skill
(`~/.blood/share/skill/` after installing the toolchain).

## Setup

Blood 0.0.25 (pinned in `package.blood`) and Clang 16+. On Linux x86-64 without sudo, any
Clang 16+ works: `ln -s /usr/lib64/llvm18/bin/clang-18 ~/.local/bin/clang`.

```sh
blood pkg lock     # fetch tui + terminal at the pinned compiler version
blood check        # type and ownership check (~0.4 s)
blood test         # 50 tests
blood lint         # 0 findings is the bar
blood build -o haunt
```

## Rules of the package

- **Keep the core pure.** `haunt.blood`, `cli.blood`, `render.blood`, `tui.apply` and
  `tui.draw` use no services. Only `store.blood`, `main.blood` and `live_frame`/`step` in
  `tui_app.blood` declare `needs { std.sys.Fs, Env, Stdio }`. Add a `needs` row to a core
  function only with a reason in the commit.
- **Every fix ships with the test that would have caught it.** Tests go in the sibling
  `*_tests.blood` and use `provide { std.sys.MemFs, std.sys.Env.Test, std.sys.Clock.Test,
  std.sys.Stdio.Capture }` for anything that touches the world. Never mock.
- **Property-test anything with a round trip.** `test "..." (seed: u64, mut random: std.Tape)`
  runs in the VM and shrinks failures; quote the shrunk case in the commit.
- **No new `caps`.** The manifest grants `Clock`, `Env`, `Fs`, `Stdio` only. A feature that needs
  the network or a subprocess is out of scope for `haunt`.
- Changelog: add a line under `Unreleased` for anything user-visible.

## Commit messages

Short imperative subject, a body that says why. `fix:`, `feat:`, `docs:`, `ci:` prefixes are
fine but not required.