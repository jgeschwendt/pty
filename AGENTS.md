# pty

Embeddable PTY sessions for Elixir hosts; a session owns its PTY through erlexec and outlives every client.

The design is `docs/index.html` — the only design source; `docs/page.css` holds only what is pty's. A fresh clone: `mise install`, `mix deps.get`, `hk install --mise`.

Under the shift sandbox (`shift-test`, installed by `sandman setup`): `mise trust` the worktree, copy `deps/` from main, compile with `MIX_OS_CONCURRENCY_LOCK=0`, and run the suite as exactly `shift-test mise x -C . -- mix test --cover` (its profile allows `/dev/ptmx`; anything spliced in between breaks the exclusion). Its `-C` must sit under `~/.grove/code` and its `--log` under that tree (the ignored `tmp/`), so a probe copy is a sibling of the worktree, never under `~/.sandman`.

The suite is ExUnit over real `cat`/`sh` PTYs, no mocks; `test/js/` drives `pty.js` under `bun test` against hand-written fakes.

## Invariants

- A bad client frame decodes to `:ignore`, never a crashed session (`Pty.Client.decode/1`).
- A cross-origin browser upgrade is refused unless `:check_origin` admits it (`Pty.Plug`).
- Reaps stop the session directly, never through the supervisor, so a slow hangup never blocks `start/2` (`Pty.Session.kill/1`).
