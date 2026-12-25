# Changelog

All notable changes to this spec. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[SemVer](https://semver.org) as defined in SPEC.md section 10.

## [1.8.0] - 2026-12-25

Added (additive, no existing vector's expected output changes):

- Sections 5.1 and 6.5: three signals. **`blocked_domain`** (response
  `domain.blocked: true`): the domain is on the API's curated blocklist of
  malicious or impersonation domains. **`free_email`** (response
  `free_email: true`): a freemail provider; `null`, the API's "not classified
  yet", reads as false. **`parked`** (response `parked: true`): a parked or
  for-sale domain. They follow `relay` and `spam_trap` in the signal table, in
  this order, so existing reason lists keep their order.
- Section 5.1: a signal source field may be a member of a nested object
  (`domain.blocked`). A missing, `null` or non-object parent reads as false.
  The other members of `domain` stay informational.
- Section 6.5: an integration that guards several forms should offer
  `free_email` per form, and must not list it by default.
- New vector files `blocked-domain.json`, `free-email.json`, `parked.json`; the
  schema's `decision_token` accepts the three names.

Changed:

- Section 6.3: the default `block_on` is
  `["invalid", "disposable", "blocked_domain"]` (was
  `["invalid", "disposable"]`). For a blocklisted domain the API answers
  `result: "unknown"` with no reason, which the old default let through. A
  configured `block_on` replaces the default, so a config that sets one adds
  `blocked_domain` itself.

This is a minor bump: new reserved names and new vectors. The new default flips
no vector, because no earlier vector had a body with `domain.blocked: true`.

## [1.7.0] - 2026-12-22

Added (additive, no existing vector's expected output changes):

- Section 5.2: the **server-signalled degrade**. A 2xx response whose body
  carries `degraded: true` is a degraded check: verdict `unknown`, no signal,
  action from `fail_open` alone, so `block_on` / `review_on` are bypassed as
  with an outage. No other body field feeds the result (`result`, `reason`,
  `relay`, `spam_trap` and later signals are ignored). The API sends it when
  the account's monthly guard quota is used up.
- Section 5.1: `degraded` is a mapped response field. The rule that an
  implementation never reads the response's `decision` object gains one
  narrow exception: on a `degraded: true` response, `decision.reasons` fills
  the result's reasons, verbatim and in order. It never influences the action
  and is never read on any other response; `decision.recommendation` stays
  unread.
- Section 6.2: **`quota_exhausted`**, the first reserved reason of a
  server-signalled degrade. A later server reason passes through without a new
  implementation.
- Section 7: `degraded` also means "the API answered that it deliberately did
  not check".
- New conformance vectors `fo-013` … `fo-021` in `vectors/fail-open.json`.

Changed (narrowed promise):

- Section 5.2: `api_unavailable` is present on every degraded check *caused by
  a transport failure* (was: on every degraded check, since 1.3.0). A
  server-signalled degrade carries only the reasons the server sent, since a
  used-up quota is a billing state, not an outage. A consumer that counts every
  degraded check reads the `degraded` flag.

This is a minor bump: one new reserved name and new optional behavior. The
narrowed promise flips no vector, because no earlier vector had a 2xx body
with `degraded: true`.

## [1.6.0] - 2026-12-21

Added (additive, no behavior change to existing vectors):

- Section 11.2: optional event field **`property_key`**, which attributes a
  decision to one guard property (a site or form) in the account's dashboard.
  Omitted when not configured, in which case events aggregate on the account
  as before. The ingest endpoint and the WordPress plugin already use the
  field; the spec had not listed it.

This is a minor bump: one new optional field, no vector changes.

## [1.5.0] - 2026-12-21

Added (additive, no behavior change to existing vectors):

- Section 6.5: **`spam_trap`, the second signal**. Sourced from the Verify API
  response field `spam_trap: true`; `spam_trap_type` says how the host was
  identified (`known_trap_domain` from a curated registry,
  `reputation_heuristic` from a scoring heuristic) and is informational. Like
  every signal it overlays the verdict rather than replacing it, and it is
  inert until the integrator lists it. `review_on` is the safer home for it:
  the heuristic source can be wrong about a real mailbox.
- Section 6.4 action resolution is now written over the signal table instead of
  naming `relay`, and pins what happens when more than one signal is active:
  one action (the strongest), and one reason per active listed signal, appended
  in the order of the section 6.5 table. With a single signal there was nothing
  to order, so this pins previously unspecified behavior rather than changing
  any existing vector.
- Section 5.1 now says explicitly that the response's own `decision` object is
  the API's recommendation to a generic caller and MUST NOT be read by an
  implementation. It was never a mapped field, but it is the obvious wrong
  place to look for a signal, and the spec never said so.
- Section 6.3 spells out the cost of inert unknown tokens: a typo and a signal
  the installed library predates look identical from the config, so an
  implementation SHOULD expose the signal names it knows.
- New conformance vectors: `vectors/spam-trap.json` (`trap-001` … `trap-012`),
  including the two-active-signal cases. `decision_token` in the vector schema
  gains `spam_trap`.

This is a minor bump: one new reserved name (`spam_trap`) and new optional
behavior; no existing vector's expected output changes.

## [1.4.1] - 2026-12-21

Editorial, no behavior change:

- Section 5: the OpenAPI document is referenced at
  `https://api.hostsherlock.com/v1/openapi.json`, the API's current host. The
  previous host keeps serving it until a date announced separately.

## [1.4.0] - 2026-11-26

Added (clarification that pins existing behavior):

- Section 4.1: the character rules hold for the last character of a part
  too. A line feed, carriage return or NUL before the `@` or before a `.`
  makes the part invalid, and an end-anchored regex has to anchor at the true
  end of the string (PCRE and Python `$` also match before a final `\n`).
- New conformance vectors in `vectors/syntax.json` (`syntax-025` …
  `syntax-028`) with `\n`, `\r` and `\0` at the end of a local part and of a
  domain label.

This is a minor bump: the profile always excluded these characters, so no
existing vector's expected output changes. Implementations that anchored with
a bare `$` accepted `syntax-025` and `syntax-026` and need a fix.

## [1.3.0] - 2026-06-30

Added (additive, no behavior change to existing vectors):

- Section 5.2: **granular degraded reasons**. A degraded check still carries
  `api_unavailable`, but an implementation that can attribute the failure now
  appends one of `api_timeout`, `api_unreachable`, `api_http_5xx`,
  `api_http_4xx`, or `api_bad_response`. This lets the telemetry tell a latency
  problem (raise the timeout budget) apart from an API-health problem apart from
  an unreachable endpoint, where before all four collapsed into
  `api_unavailable`.
- Section 6.2 reasons table lists the five new reserved names (all local-only).
- New conformance vectors in `vectors/fail-open.json` (`fo-007` … `fo-012`) and
  an extended transport-mock form in the vector schema: an `api` object with a
  `fail` key (`timeout` / `connection` / `http` + `status` / `bad_response`)
  describes a specific transport failure to simulate.

This is a minor bump: five new reserved names and new optional behavior.
`api_unavailable` stays present on every degraded check, so no existing
vector's expected output changes.

## [1.2.0] - 2026-06-19

Added (additive, no behavior change to existing vectors):

- Section 6.5: **signals**. A signal is a boolean response property that an
  integrator can place in `block_on` / `review_on` alongside verdicts. Unlike a
  verdict, a signal overlays rather than replaces the classification (an address
  can be both `valid` and a signal). The first signal is `relay`.
- `relay`: relay / forwarding / alias-masking services (SimpleLogin, Apple Hide
  My Email, Cloudflare Email Routing, …). Sourced from the Verify API response
  field `relay: true`; `relay_provider` names the service (informational). A
  relay address is deliverable and reaches a real person, just masked, so
  `relay` is inert by default and only acts when listed in `block_on` /
  `review_on`. When it drives the action, the reason `relay` is appended.
- Section 6.4 action resolution now folds the `relay` signal in. Existing
  verdict-only configs are unaffected (an unlisted signal does nothing, an
  unknown token is inert).
- New conformance vectors: `vectors/relay.json`.

This is a minor bump: a new reserved name (`relay`) and new optional behavior;
no existing vector's expected output changes.

## [1.1.0] - 2026-06-13

Added (additive, no behavior change to existing vectors):

- Section 11: optional decision-telemetry contract. Defines the event shape
  (domain only, never the full address), fire-and-forget / fail-silent /
  batched / key-gated reporting semantics, and the `POST /v1/guard/events`
  transport. No conformance vectors: telemetry is an outbound side effect,
  not a verdict. Implemented server-side in EmailSherlock EM-995.

## [1.0.0] - 2026-06-13

Stable. The PHP core library
([email-guard-core-php](https://github.com/Emailsherlock1/email-guard-core-php))
runs green against the full vector set as the reference implementation.
No behavior changes against rc.1; vector files now carry
`spec_version: 1.0.0`.

## [1.0.0-rc.1] - 2026-06-11

First public draft. Becomes 1.0.0 when the PHP core-lib runs green against
the full vector set.

### Added

- SPEC.md: normalization, local checks (syntax profile, reserved TLD,
  disposable snapshot), remote check semantics, decision model
  (block_on / review_on / fail_open), result object, conformance procedure,
  disposable snapshot format.
- 67 conformance vectors across six categories: syntax, reserved-tld,
  disposable, decision, api-mapping, fail-open.
- JSON Schema for the vector file format.
- Disposable snapshot test fixture.
