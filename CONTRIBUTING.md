# Contributing

This repository (`zhemed/tsubasa`) is independently maintained from
[AFK-in-RL/tsubasa](https://github.com/AFK-in-RL/tsubasa); see
[ops-docs/INDEPENDENCE.md](ops-docs/INDEPENDENCE.md).

Reports with numbers are as welcome as code: what you ran, on what, and what
came out. Several fixes in this project began as one.

For code:

- One change to a pull request. A change that needs a second one says so and
  leaves it for the next.
- A change that claims speed comes with the benchmark and the processor it ran
  on; one that fixes a fault comes with a test that fails without it.
- `go vet ./...` and `go test ./...` pass.
- A test listens on the loopback and nowhere else. On any other address the
  system's firewall asks whoever is at the screen whether to allow it, and
  asks again for every new test binary. `go run ./tools/bindcheck` names the
  tests that do.

## What you agree to by sending a change

This repository is distributed under the
[PolyForm Noncommercial License 1.0.0](LICENSE). By opening a pull request you
state that:

1. the change is your own work, or you have the right to submit it; and
2. the maintainers of this repository may use, change and distribute it under
   this repository's licence.

You keep the copyright of what you wrote. The pull request template asks you
to tick a box saying so. Commercial licensing of the original project remains
with its author, AFK-in-RL; this repository grants no commercial licence.
