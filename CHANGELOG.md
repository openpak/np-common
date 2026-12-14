# Changelog: np-common

## v0.3.2 — 2026-12-14

- Handle termination during service restarts. Run drains the HTTP and TLS servers concurrently within a shared six-second budget.

## v0.3.0 - 2026-11-05

- `ticket`: a game's ticket-request cookie (24 bytes) can ride in the NP ticket. `Identity.Cookie` (not part of the
  JSON claims) is written as a 13th field after the firmware's twelve, inside the signed envelope, and `Verify`
  returns it. `Verify` now measures the envelope instead of assuming 272 bytes, so tickets with and without a cookie
  both verify; the firmware field order is untouched. Needed by Demonware (Modern Warfare 3 PS3), which uses the cookie
  as the 3DES key of its auth reply (openpak/prds#132).

## v0.2.1 - 2026-11-04

- New `capture` package and `NP_CAPTURE_DIR` in `nphttp.Run`: full request capture to daily
  `capture-YYYY-MM-DD.jsonl` (host, URI, headers, body up to 16 KiB, status, response headers, TLS client
  hello SNI), kept 90 days, mode 0600. Credential headers, token/ticket/password-looking query and form
  values and the bodies of authentication paths are masked or skipped before writing. Off when the variable
  is unset. For card #130 P0 (PS3 Store protocol discovery).

## v0.2.0 - 2026-11-04

- `events.Consumer.Purge` (optional): called once per `account_deleted` event so a service can drop its own
  per-account rows (account erasure, card #120). Unset keeps the old behaviour (cut sessions only).

## v0.1.2 — 2026-11-03

- New `httplog` package: one stderr line per request, `http <method> <path> -> <status> <duration>ms`.
  Never the query string, headers, cookies, tokens, passwords or bodies; `/healthz` is skipped; the
  status writer keeps `http.Flusher`, `http.Hijacker` and `http.ResponseController` working.
  `httplog.Command` gives non-HTTP handlers the same shape (`cmd <name> -> <result> <duration>ms`).
- `nphttp.Logging` now uses it (it used slog without a duration); the PS3 status header is appended
  as `ps3_status=<n>` when the handler sets one.
