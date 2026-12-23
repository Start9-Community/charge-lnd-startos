# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Never model `charge.config` as INI, and validate it only through `charge-lnd --check` on `.charge.config.candidate`.** An INI round trip corrupts its interpolation, dotted keys and ordered cascading sections and strips comments; the candidate is unwatched so an invalid submission never restarts the daemon.
- **Keep the seeded config fully commented out, the loop's 60 s retry, and `--grpc` omitted while LND's address is unresolved.** A fresh install must change no fees, and the service must start before LND's first unlock and heal onto the address once it appears.
