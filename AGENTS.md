This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide effects` for needs/provide, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk). `blood lint` before finishing.
Only `pub fn main` is a runnable program; test everything else through `blood test`.
Rules of this package: nothing outside `store.blood`, `main.blood` and `step`/`live_frame` in `tui_app.blood` may declare `needs { std.sys.Fs | Env | Stdio }`. `haunt.blood`, `cli.blood`, `format.blood` (except the `needs { std.sys.Clock }` date helpers), `render.blood`, `tui.apply` and `tui.draw` stay pure so tests need no services.