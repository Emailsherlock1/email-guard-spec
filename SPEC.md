# Email-Guard Specification

Version: 1.8.0
Status: stable. Reference implementation:
[email-guard-core-php](https://github.com/Emailsherlock1/email-guard-core-php)

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are to be
interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Scope

Email-Guard answers one question at form-submit time: should this form accept
the email address the visitor just typed? It is a guard for signups and
checkouts, not a list-cleaning tool and not an MTA.

This document specifies:

- the **local checks** every implementation runs without network access
  (section 4)
- the **remote check** against the EmailSherlock Verify API and how its
  response maps into the model (section 5)
- the **decision model** that turns facts into an action (section 6)
- the **result object** an implementation returns (section 7)
- the **conformance vectors** that pin all of the above across languages
  (section 8)
- the **data formats** for bundled artifacts (section 9)

It deliberately does not specify framework integration surface (constraints,
form options, plugin hooks). That belongs to each integration.

## 2. Terminology

| Term | Meaning |
|------|---------|
| guard | A configured instance of an implementation, ready to check addresses |
| verdict | The classification of an address: one of the values in section 6.1 |
| action | What the form should do: `allow`, `deny`, or `review` |
| reason | A machine-readable code explaining the verdict (section 6.2) |
| local check | A check that runs in-process with bundled data, no network |
| remote check | A call to `POST /v1/verify/single` on the Verify API |
| degraded | The guard wanted the remote check but the API was unusable |

## 3. Input normalization

Before any check, an implementation MUST:

1. Trim ASCII whitespace (space, tab, CR, LF) from both ends of the input.
2. Use the trimmed string as the address under test. The domain part is
   compared case-insensitively everywhere; implementations SHOULD lowercase
   it once and reuse that. The local part keeps its original case (it is sent
   to the API as typed).

No other rewriting. The guard never "fixes" an address.

## 4. Local checks

Local checks run in order. The first check that produces a verdict ends the
local phase; later checks and the remote check are skipped. If no local check
produces a verdict, the address proceeds to the remote check (section 5).

Order: syntax (4.1), then reserved TLD (4.2), then disposable snapshot (4.3).

Local checks can only produce negative verdicts (`invalid`, `disposable`).
Passing all local checks proves nothing about deliverability, so the local
phase alone never yields `valid`. Without an API key the final verdict for a
clean address is `unknown`.

### 4.1 Syntax

A pragmatic profile, not full RFC 5322. The target is text a human typed into
a form field. Quoted local parts, address literals, comments, and folding
whitespace are legal in mail headers but never legitimate signup input, so
this profile rejects them. Where this profile and the RFC disagree, the
profile wins and a conformance vector pins the behavior.

**Structural rules.** These always apply:

- The address MUST contain exactly one `@`.
- The local part (before `@`) and the domain part (after `@`) MUST both be
  non-empty.

**Profile rules.** These apply per part, and are skipped for a part that
contains any non-ASCII character (see "International addresses" below):

Local part:

- 1 to 64 characters.
- Allowed characters: `A-Z a-z 0-9` and `! # $ % & ' * + - / = ? ^ _ ` { | } ~ .`
- MUST NOT start or end with `.` and MUST NOT contain `..`.
- Quoted strings (`"jane doe"@…`) are not part of the profile; the `"` and
  space characters are simply not allowed, which rejects them.

Domain part:

- 4 to 253 characters.
- At least two labels separated by `.`. A trailing dot means an empty final
  label and is invalid.
- Each label: 1 to 63 characters from `A-Z a-z 0-9 -`, not starting or
  ending with `-`.
- The final label (the TLD): at least 2 characters, not all digits. This
  also rejects address literals like `[192.168.0.1]`.

A violation produces verdict `invalid` with reason `bad_syntax`.

The character rules hold for every character of a part, the last one
included. Trimming (section 3) only removes whitespace at the ends of the
whole input, so a line break or other control character before the `@` or
before a `.` stays in its part and makes it invalid. Implementations that
check a part with an end-anchored regex MUST anchor at the true end of the
string: in PCRE and Python `$` also matches before a final line feed, so use
`\z` (PCRE), the `D` modifier (PCRE) or `re.fullmatch` (Python). Pinned by
`syntax-025` to `syntax-028` (added in 1.4.0).

**International addresses.** If a part contains any code point above U+007F,
its profile rules are skipped and that part is treated as syntactically
acceptable. Rationale: the guard blocks what it can prove is junk. A strict
ASCII profile would reject internationalized addresses (RFC 6531) that real
people use; proving them undeliverable is the API's job, not a regex's.

### 4.2 Reserved TLD

Domains under reserved names can never receive public mail. The check runs on
the lowercased domain part and produces verdict `invalid` with reason
`reserved_tld` when one of these matches:

- the final label is a **reserved TLD**: `test`, `example`, `invalid`,
  `localhost`, `local`, `onion`, `alt`, `internal`
- the domain equals, or is a subdomain of, a **reserved domain**:
  `example.com`, `example.net`, `example.org`

Subdomain matching means suffix-with-dot: `mail.example.org` matches
`example.org`; `exampleshop.com` does not.

Sources: [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606) /
[RFC 6761](https://www.rfc-editor.org/rfc/rfc6761) (`test`, `example`,
`invalid`, `localhost`, the `example.*` domains),
[RFC 6762](https://www.rfc-editor.org/rfc/rfc6762) (`local`),
[RFC 7686](https://www.rfc-editor.org/rfc/rfc7686) (`onion`),
[RFC 9476](https://www.rfc-editor.org/rfc/rfc9476) (`alt`), and the
[ICANN board resolution of 2024-07-29](https://www.icann.org/en/board-activities-and-meetings/materials/approved-resolutions-special-meeting-of-the-icann-board-29-07-2024-en)
(`internal`).

This list is part of the spec. Adding a name is a minor version bump,
removing one is a major bump.

### 4.3 Disposable snapshot

Implementations bundle a versioned snapshot of disposable-mail domains
(format in section 9.1). The check compares the lowercased domain part
against the snapshot with **exact matching**: the domain matches an entry or
it does not. No suffix matching.

Exact matching is deliberate: the Verify API matches its live list the same
way, and the local check MUST NOT block an address the API would let pass.
A subdomain of a disposable provider falls through to the remote check.

A match produces verdict `disposable` with reason `disposable_provider`.

The snapshot is a point-in-time export of the API's live list. It catches the
bulk of disposable traffic for free; the live list behind an API key catches
the rest.

## 5. Remote check

The remote check runs when all three hold:

1. no local check produced a verdict,
2. an API key is configured,
3. the transport is able to try (no open circuit breaker, if implemented).

The implementation sends `POST /v1/verify/single` with the normalized address
and the configured key, and applies a total timeout of `timeout_ms`
(default 800). The endpoint contract, all response fields, and authentication
are specified by the published OpenAPI document at
`https://api.hostsherlock.com/v1/openapi.json`; this spec does not duplicate it.

### 5.1 Response mapping

These response fields feed the decision model:

- `degraded`, when boolean `true`, means the API deliberately did not check
  the address (since 1.7.0). The check is then degraded and section 5.2
  decides the result; none of the fields below is read. A missing field, or
  one that is not boolean `true`, reads as false, and the response maps as
  below.
- `result` is the verdict, verbatim. The API enum (`valid`, `invalid`,
  `catch_all`, `disposable`, `role`, `unknown`) is identical to the verdict
  enum in section 6.1.
- `reason`, when non-null, is appended to the result's reason list.
- Every **signal source field** named in the table in section 6.5 (`relay`
  since 1.2.0, `spam_trap` since 1.5.0, `domain.blocked`, `free_email` and
  `parked` since 1.8.0) sets its signal when the field is boolean `true`. A
  signal overlays the verdict instead of replacing it: an address can be both
  `valid` and `relay`, or both `catch_all` and `spam_trap`. A signal influences
  the action only when `block_on` / `review_on` lists it; otherwise it is
  informational. A missing field, or one that is not boolean `true`, reads as
  false. That covers `free_email: null`, which the API sends for a domain it
  has not classified yet: not classified is not free mail.
- A source field written with a dot is a member of a nested object:
  `domain.blocked` is the `blocked` member of the `domain` object. A `domain`
  that is missing, `null`, or not an object reads as false, like any other
  missing field.

Everything else in the response is informational: `score`, `deliverable`, the
signal detail fields (`relay_provider`, `spam_trap_type`,
`domain.blocked_label`), and every other member of the `domain` object. The
response also carries its own `decision` object. That is the API's
recommendation to a generic caller, computed without any knowledge of this
guard's configuration, and implementations MUST NOT read it: the guard's action
comes from section 6.4 and nothing else. There is one narrow exception, added
in 1.7.0: on a response with `degraded: true`, an implementation reads
`decision.reasons`, and only to fill the result's reasons (section 5.2). It
never reads `decision.reasons` on any other response, never lets it influence
the action, and never reads `decision.recommendation` at all. Implementations SHOULD expose the raw
response to callers but MUST NOT let it influence the action beyond the signal
rules in section 6.5.

An API answer of `result: "unknown"` (greylisting, SMTP timeout, a deferred
batch) is a normal verdict and flows through the decision model like any
other. It is not degradation.

### 5.2 Failure semantics

A check is **degraded** in two ways:

- **Transport failure:** connection failure, total timeout exceeded, or any
  non-2xx HTTP status. There is no retry at check time; one form submit gets
  at most one API call.
- **Server-signalled degrade** (since 1.7.0): a 2xx response whose body
  carries `degraded: true`. The API answered, but deliberately did not check
  the address, for example because the account's monthly guard quota is used
  up.

Either way the check yields verdict `unknown`, sets `degraded: true` on the
result, sets no signal, and its action is decided by `fail_open` alone
(section 6.4). The two differ only in their reasons.

**Server-signalled degrade.** The result's reasons are the strings of the
body's `decision.reasons` list, verbatim and in their order; an entry that is
not a string is skipped. When the list is empty, missing, or not a list, or
the body has no `decision` object, the reasons are empty and the `degraded`
flag alone carries the state. `api_unavailable` is not added: a used-up quota
is a billing state, not an outage. No other field of the body feeds the
result, not `result`, not `reason`, and not a signal source field (any row of
the section 6.5 table, including those a later version adds), so a stale `relay: true` in
the body never acts. The reserved name for the quota case is `quota_exhausted`
(section 6.2); a future server reason passes through the same way and needs no
new implementation. An implementation does not pause the API after such a
response: the next check calls it again, and the server answers from cache
until the quota resets.

**Transport failure.** The result carries `api_unavailable` as its first
reason.

When the implementation can attribute the failure, it appends one granular
reason after `api_unavailable` so telemetry can tell "the API was slow" apart
from "the API errored" apart from "the API was unreachable":

| Granular reason | Cause |
|-----------------|-------|
| `api_timeout` | the total or connect timeout budget was exceeded |
| `api_unreachable` | DNS, TLS, or connection failure before any HTTP status |
| `api_http_5xx` | the API answered a 5xx status |
| `api_http_4xx` | the API answered a 4xx status (bad key, rate limit, …) |
| `api_bad_response` | a 2xx answer whose body was not the expected JSON |

The granular reason is best-effort: a transport that cannot separate a timeout
from a connection failure (a PSR-18 client that surfaces both as one exception,
for example) MAY omit it and leave `api_unavailable` standing alone.
`api_unavailable` is present on every degraded check caused by a transport
failure, so a consumer that only counts outages never has to special-case the
granular set. A server-signalled degrade does not carry it (since 1.7.0); a
consumer that counts every degraded check reads the `degraded` flag. The HTTP status
code is deliberately not part of the reason name, which keeps the reason set
bounded; an implementation MAY expose the code elsewhere (the raw response, a
log line).

Implementations SHOULD cache recent API responses keyed by address (the API
itself answers from cache where it can) and MAY add a circuit breaker that
skips the transport for a short window after repeated failures. Both produce
the same observable states as above: a circuit-breaker skip is a degraded
check.

## 6. Decision model

### 6.1 Verdicts

```
valid | invalid | disposable | role | catch_all | unknown
```

Same strings as the API's `result` field. `unknown` covers three situations:
clean address with no API key, API answered `unknown`, or degraded check.

### 6.2 Reasons

Reasons from local checks:

| Reason | Produced by |
|--------|-------------|
| `bad_syntax` | section 4.1 (also used by the API's syntax layer) |
| `reserved_tld` | section 4.2 (local only) |
| `disposable_provider` | section 4.3 (also used by the API) |
| `api_unavailable` | section 5.2 (local only) |
| `api_timeout` | section 5.2 (local only) |
| `api_unreachable` | section 5.2 (local only) |
| `api_http_4xx` | section 5.2 (local only) |
| `api_http_5xx` | section 5.2 (local only) |
| `api_bad_response` | section 5.2 (local only) |

Reasons from a server-signalled degrade (section 5.2) arrive in the response's
`decision.reasons` list and pass through verbatim. The reserved names:

| Reason | Produced by |
|--------|-------------|
| `quota_exhausted` | the API, when the account's monthly guard quota is used up (since 1.7.0) |

Reasons from the API arrive in the `reason` response field and pass through
verbatim (`no_mx`, `mailbox_accepts`, `mailbox_not_found`, `role_address`,
`catch_all_domain`, `greylisted`, `smtp_timeout`, `smtp_unreachable`,
`verification_pending`, and any value a future API version adds).
Implementations MUST pass unrecognized reason strings through rather than
reject them.

When a signal is active (section 6.5), its name is appended to the reason
list. The signal names are `relay`, `spam_trap`, `blocked_domain`,
`free_email` and `parked`.

### 6.3 Configuration

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `api_key` | string or null | null | null disables the remote check |
| `block_on` | list of verdicts and signals | `["invalid", "disposable", "blocked_domain"]` | verdicts (and signals, section 6.5) that deny |
| `review_on` | list of verdicts and signals | `[]` | verdicts (and signals, section 6.5) that flag for review |
| `fail_open` | bool | `true` | what a degraded check does |
| `timeout_ms` | int | `800` | total budget for the remote check |

Policy belongs to the integrating developer. The defaults block what is
provably junk and let everything debatable (role addresses, catch-all
domains, unknowns) through. `review` is for flows that have a second gate:
hold the signup, require email confirmation, queue for a human.

`blocked_domain` is in the default `block_on` since 1.8.0 (it was
`["invalid", "disposable"]` before). It is the one signal the defaults list,
because its source is a curated list of malicious and impersonation domains, not
a heuristic. The API does not probe a mailbox on such a domain and typically
answers `result: "unknown"` with no reason, so without the signal the default
policy would let a confirmed phishing domain through as an ordinary unknown. A configured `block_on`
replaces the default list as a whole; an integrator who sets one and wants
blocklisted domains denied names `blocked_domain` in it.

`block_on` / `review_on` accept verdicts (section 6.1) and signals
(section 6.5). An unknown token is inert: it matches nothing and is not an
error, so an integrator can list a signal name against a core library that
predates it without breaking. The cost of that tolerance is that a typo, and a
signal the installed library does not implement yet, are indistinguishable from
the config alone: both simply do nothing. An implementation SHOULD therefore
expose the signal names it knows (a constant, a documented list) so an
integrator can tell the two apart.

### 6.4 Action resolution

```
active   = [name for name in SIGNALS if signal(name)]

if degraded:
    action = fail_open ? allow : deny
else:
    blocked  = verdict in block_on  or any(name in block_on  for name in active)
    reviewed = verdict in review_on or any(name in review_on for name in active)
    action = blocked ? deny : reviewed ? review : allow
```

`SIGNALS` is the signal table of section 6.5, in the order it lists them; each
signal is false unless the remote check set it. Four rules fall out of this and
are pinned by vectors:

- `deny` beats `review`: a verdict or signal listed in both lists denies.
- A signal only acts when listed. The default `block_on` lists `blocked_domain`
  (section 6.3); every other signal is inert until the integrator opts in, so an
  address carrying one passes on its verdict.
- Signals do not compete. Two active signals produce one action (the strongest
  of the two), and each appends its own reason, in the order of the section 6.5
  table rather than the order of `block_on` / `review_on`. That order is a
  conformance detail, not a ranking: reason lists are compared as sequences
  across implementations, so it has to be pinned somewhere.
- Degradation bypasses `block_on` and `review_on` entirely. Listing
  `unknown` in `block_on` is a statement about *answered* unknowns
  (greylisting, missing key); it MUST NOT turn an API outage, or a used-up
  quota (section 5.2), into a wall of rejected signups. Operators who want that behavior set
  `fail_open: false`, which says exactly that.

Fail-open is the default because the cost asymmetry is stark: a blocked
legitimate customer is worth more than a leaked junk signup.

### 6.5 Signals

A *signal* is a boolean property of the remote response that an integrator can
place in `block_on` / `review_on` next to verdicts. Unlike a verdict, a signal
does not replace the verdict: the address keeps its `valid` / `catch_all` / …
classification and may also carry the signal.

The table is the normative list, and its order is the order signals append
their reasons (section 6.4):

| Signal | Source | Since | Meaning |
|--------|--------|-------|---------|
| `relay` | response `relay: true` | 1.2.0 | the address sits on a relay / forwarding / alias-masking service (SimpleLogin, Apple Hide My Email, Cloudflare Email Routing, …). It is deliverable and reaches a real person, just masked. `relay_provider` names the service and is informational. |
| `spam_trap` | response `spam_trap: true` | 1.5.0 | the mail host is a known or suspected spam trap. The address may well accept mail, which is the point: sending to a trap is what damages a sender reputation. `spam_trap_type` says how it was identified (`known_trap_domain` from a curated registry, `reputation_heuristic` from a scoring heuristic) and is informational. |
| `blocked_domain` | response `domain.blocked: true` | 1.8.0 | the domain is on the API's curated blocklist of malicious or impersonation domains. Listed in the default `block_on`. `domain.blocked_label` is a short public label for the reason (`confirmed phishing`), when one was recorded, and is informational. |
| `free_email` | response `free_email: true` | 1.8.0 | the domain is a freemail provider (gmail.com, web.de, …). `null` means the domain is not classified yet and reads as false. No detail field. |
| `parked` | response `parked: true` | 1.8.0 | the domain is parked or for sale, which rarely runs a real mailbox. No detail field. |

Rules:

- A signal influences the action only when `block_on` or `review_on` lists it
  (section 6.4). The default policy lists `blocked_domain` and no other signal.
- A signal is **active** when it is true and listed in `block_on` or
  `review_on`. When a signal is active, its name is appended to the result's
  reasons (so telemetry, section 11, and the dashboard can attribute the
  decision), even if a verdict independently produced the same or a stronger
  action.
- Signals are produced only by the remote check. Local checks and degraded
  checks never set them (every signal is false), so a signal never fires
  without an API answer.
- A signal name is reserved once this spec lists it, so an implementation MUST
  NOT mint signal names of its own: an integrator's `block_on` entry has to
  mean the same thing in every language.

Which list a signal belongs in is the integrator's call, and the spec pins the
mechanics rather than the policy. `spam_trap` is worth one note anyway, because
its two sources differ in confidence: `known_trap_domain` is curated, while
`reputation_heuristic` is inferred and can be wrong about a real mailbox.
`review_on` is therefore the safer home for it, and `block_on` a deliberate
choice to reject a small number of real addresses to keep every trap out.

`free_email` says nothing bad about an address: most private people use one.
It belongs in a policy only for a form that expects business addresses, such as
a B2B lead form, and not for a newsletter or a shop. An integration that guards
several forms with one configuration SHOULD let the integrator set `free_email`
per form, and MUST NOT list it by default.

## 7. Result object

A check returns at least these four fields (naming may follow language
convention, e.g. `apiCalled` in JS; the conformance harness maps them):

| Field | Type | Meaning |
|-------|------|---------|
| `verdict` | string | section 6.1 |
| `action` | string | `allow`, `deny`, or `review` |
| `reasons` | list of strings | ordered, possibly empty |
| `degraded` | bool | true only when a wanted API call failed, or the API answered that it deliberately did not check (section 5.2) |

`degraded` is false when no key is configured: the absence of a key is a
configuration, not an outage.

Implementations MAY add fields (the raw API response, timing) but MUST NOT
change the meaning of these four.

## 8. Conformance

The files under [vectors/](vectors/) are the normative test set. Each file
holds vectors for one category; [vectors/schema.json](vectors/schema.json)
describes the format.

A vector provides:

- `input.email`: the raw form input, untrimmed.
- `input.config`: partial configuration; omitted keys take the defaults from
  section 6.3.
- `input.api`: the mocked transport. `null` when no key is configured,
  the string `"unavailable"` to simulate timeout or 5xx, or an object that
  the mock returns as the parsed API response body.
- `expected`: `verdict`, `action`, `reasons`, `degraded`, plus `api_called`
  (whether the implementation hit the transport at all).

A conforming implementation:

1. loads every `vectors/*.json` file,
2. installs [vectors/fixtures/disposable-snapshot.json](vectors/fixtures/disposable-snapshot.json)
   as its bundled snapshot,
3. for each vector, builds a guard from the config, wires the transport mock,
   checks the email, and asserts all five expected values.

All vectors MUST pass. `expected.api_called` is part of the assertion: it
proves local short-circuits never burn an API call.

## 9. Data formats

### 9.1 Disposable snapshot

A JSON document, published versioned (one source, consumed by every
core library per release; no live fetching):

```json
{
  "format": "email-guard-disposable/1",
  "version": "2026.06.11",
  "generated_at": "2026-06-11T04:00:00Z",
  "count": 3,
  "domains": ["10minutemail.com", "guerrillamail.com", "mailinator.com"]
}
```

- `format`: literal `email-guard-disposable/1`; a breaking change to this
  shape bumps the suffix.
- `version`: calendar version of the export, `YYYY.MM.DD`.
- `domains`: lowercase, ASCII (IDNs in punycode), sorted, unique. `count`
  MUST equal the array length; consumers SHOULD verify it on load.

### 9.2 Reserved names

The reserved TLD and reserved domain lists live in section 4.2 of this
document and in the conformance vectors. They are small and change on the
timescale of RFCs, so they ship as part of each core library release rather
than as a separate artifact.

## 10. Versioning

This spec follows [SemVer](https://semver.org).

- **Major**: any change that flips an existing vector's expected output, or
  removes a reserved name, verdict, action, or result field.
- **Minor**: new vectors, new reserved names, new optional config keys,
  clarifications that pin previously unspecified behavior.
- **Patch**: editorial fixes that change no behavior.

Core libraries state which spec version they implement and embed the vector
set of that version in their test suite.

## 11. Decision telemetry (optional, added in 1.1.0)

An integration MAY report each decision back to EmailSherlock so the account
owner can see what the guard blocks. This is the data unlock behind the guard
dashboard: without a key the guard blocks silently, with a key you see what it
blocked. Reporting is entirely optional and never changes a decision.

### 11.1 Privacy: domain only, never the address

A telemetry event carries the **domain**, never the local part and never the
full address. A bare domain (`mailinator.com`) is not personal data; the
local part is. The analytics this feeds (top blocked domains, action/reason
counts, degraded rate) need nothing more, so an event MUST NOT include the
address. An implementation that cannot extract a domain (syntax failed before
an `@`) sends `domain: null`.

### 11.2 Event shape

```json
{
  "domain": "mailinator.com",
  "verdict": "disposable",
  "action": "deny",
  "reasons": ["disposable_provider"],
  "degraded": false,
  "source": "local",
  "integration": "symfony-bundle",
  "lib_version": "0.1.2",
  "spec_version": "1.0.0",
  "property_key": "egp_4f3c2a1b8d9e0f1a2b3c4d5e6f70819a"
}
```

- `domain`: lowercased domain part, or null. Never the full address.
- `verdict`, `action`, `degraded`: as in sections 6 and 7.
- `reasons`: the result's reason list, verbatim.
- `source`: `local` if a local check decided it, `remote` if the API did.
- `integration`, `lib_version`, `spec_version`: optional provenance strings.
- `property_key`: optional, added in 1.6.0. The key of a guard property (one
  site or form in the account's dashboard) this event belongs to. An
  implementation that offers it takes the key from the integrator's config,
  sends the same value on every event, and omits the field when none is
  configured. The server attributes the event to the property when the key
  names an active property of the reporting account, and to the account as a
  whole otherwise, so a wrong key never rejects an event. It is a label, not a
  credential: it does not enable reporting (section 11.3 stays gated on the
  API key) and never changes a decision.

### 11.3 Reporting semantics

- **Fire-and-forget, fail-silent.** Reporting MUST NOT delay or change the
  form submit. In PHP, report after `fastcgi_finish_request`. A failed report
  is dropped, never surfaced to the visitor.
- **Batched.** Events SHOULD be sent in batches, not one request per submit.
- **Key-gated.** Reporting runs only when an API key is configured. No key,
  no telemetry.
- **Transport.** `POST /v1/guard/events` with `{ "events": [ ... ] }`. The
  endpoint is free (no credits), returns `202 { accepted, rejected }`, and
  drops malformed items rather than rejecting the whole batch. The full
  request/response contract lives in the published OpenAPI document, not here.

### 11.4 No conformance vectors

Unlike the decision model, telemetry has no conformance vectors: it is an
outbound side effect, not a verdict, so there is nothing for the cross-language
vector set to pin. The endpoint contract is covered by the server's own tests.
