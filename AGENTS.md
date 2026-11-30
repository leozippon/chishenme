# Repository Guidelines

## Repository Overview

`chishenme` is a self-contained single-binary Go web application (Go 1.27+, embedded mobile-first web UI, SQLite) for household 7-day meal planning, pantry tracking, recipe reuse, and aggregated grocery lists.


## Repository Guardrails

- Keep the frontend free of external network assets and third-party CDNs.
- Keep optional DeepSeek recipe-generation credentials strictly server-side; never expose API keys to the browser or commit local secrets/databases.
- Validate changes with `make test` (`go vet` + `go test`) before committing.
