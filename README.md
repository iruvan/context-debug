# context-debug

[![Test](https://github.com/iruvan/context-debug/actions/workflows/test.yml/badge.svg)](https://github.com/iruvan/context-debug/actions/workflows/test.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/iruvan/context-debug.svg)](https://pkg.go.dev/github.com/iruvan/context-debug)

A tiny Go package for collecting per-dependency-call debug data (name,
request, response, error, duration) on a `context.Context`, so a service can
attach a debug trail to a request and return it only when debug mode is on —
no global state, no changes to function signatures.

## Install

```
go get github.com/iruvan/context-debug
```

## Usage

```go
import contextdebug "github.com/iruvan/context-debug"

// Enable debug collection for this request (e.g. behind a header/flag).
ctx = contextdebug.New(ctx)

// Inside a dependency call, record what happened. This is a no-op if
// debug mode was never enabled on ctx.
start := time.Now()
resp, err := someDependencyCall(ctx, req)
contextdebug.Collect(ctx, contextdebug.Entry{
	Name:       "DepDB.GetUsers",
	Request:    req,
	Response:   resp,
	Error:      err,
	DurationMs: int(time.Since(start).Milliseconds()),
})

// Later (e.g. when building the HTTP response), pull everything collected.
if contextdebug.Enabled(ctx) {
	entries := contextdebug.Snapshot(ctx) // []contextdebug.Entry
}
```

### Capping the number of entries

By default a debug store keeps every entry it's given. Pass `Option` to
`New` to cap it, so a request that fans out to many dependencies can't grow
the debug trail unbounded:

```go
ctx = contextdebug.New(ctx, contextdebug.Option{EntriesLimit: 20})
```

## API

- `New(ctx context.Context, opt ...Option) context.Context` — attaches a
  fresh debug store to `ctx` and returns the derived context. Call it once
  per request, only when you want debug mode enabled.
- `Enabled(ctx context.Context) bool` — reports whether `ctx` (or an
  ancestor) has an active debug store.
- `Collect(ctx context.Context, entry Entry)` — appends `entry` to `ctx`'s
  debug store. No-op if debug mode isn't enabled, so call sites don't need
  to guard every call with `Enabled`.
- `Snapshot(ctx context.Context) []Entry` — returns a copy of all entries
  collected so far, or `nil` if debug mode isn't enabled.
- `Entry` — `Name`, `Request`, `Response`, `Error`, `DurationMs`, and an
  optional `Custom map[string]any` for any extra fields you want to attach.
- `Option{EntriesLimit int}` — caps the number of entries a store retains;
  `0` (the default) means unlimited.

## Example

`example/` is a runnable HTTP service that wires this up end-to-end: a
handler enables debug mode based on an `is-debug: 1` request header, calls a
Postgres query and an external HTTP API through instrumented dependency
methods, and includes the collected `Entry` values in the JSON response
when debug mode was on.

It ships with Docker Compose and a Makefile, so no local Postgres or manual
table setup is needed — the `users` table is created and seeded on first
start:

```
cd example
make run      # start the seeded Postgres in Docker, then run the service
make request  # in another shell: curl -H "is-debug: 1" localhost:8023/test-1
make down     # stop Postgres (make clean also drops the data)
```

Or point it at your own database:

```
POSTGRES_DSN="postgres://user@localhost:5432/postgres?sslmode=disable" go run .
```

Example Debug Output:

![img.png](docs/dbg_output.png)

## Production use

`context-debug` stores whatever you pass to `Collect` — full request and
response payloads included — and the example returns them in the HTTP
response. That is exactly what you want while debugging, and exactly what you
must not expose to arbitrary callers. Before enabling it outside a local or
staging environment:

- **Gate who can turn it on.** The example enables debug mode from a plain
  `is-debug: 1` header so it is easy to try. In a real service, call `New`
  only for authenticated, authorized callers (for example an internal role or
  an allow-listed service identity), never from an unauthenticated header or
  query parameter.
- **Redact before you collect.** Strip or mask secrets and personal data
  (tokens, passwords, card or account numbers, emails, phone numbers) from
  `Request` and `Response` before passing them to `Collect`. The package
  stores values as given; it does not redact for you.
- **Keep it out of logs and caches.** The collected entries are meant for the
  caller who asked for them. Avoid writing them to shared logs, and make sure
  debug responses are not cached by proxies or CDNs.
- **Bound the size.** Use `Option{EntriesLimit: N}` so a request that fans out
  to many dependencies cannot grow its debug trail without limit.

## Why not OpenTelemetry?

If you already run distributed tracing, use it — OpenTelemetry spans and a
tracing backend are the right tool for always-on, cross-service visibility.
`context-debug` is meant for a narrower case:

- **On demand, per request.** Nothing is collected unless debug mode is
  enabled for that request, so there is no sampling to tune and no cost on
  normal traffic.
- **Full payloads, returned inline.** The debug trail comes back with the
  response you are already looking at, instead of being looked up in a
  separate tracing UI. Tracing setups usually avoid recording full payloads
  as span attributes.
- **No infrastructure.** No collector, exporter or backend — a context value
  and a mutex-protected slice.

The two can live side by side: tracing for the fleet, `context-debug` for the
one request you are trying to understand right now.

## Development

```
go test ./...
```
