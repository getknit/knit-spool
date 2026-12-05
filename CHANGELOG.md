---
changelog: "0.1"
product:
  name: Knit Spool
  vendor: Knit
  homepage: https://github.com/getknit/knit-spool
  id: knit-spool
  description: Scoped, blinded store-and-forward relay for Knit's Internet plane.
  platforms: [linux]
  versioning: semver
  category: Developer Tools
document:
  updated: 2026-11-26T10:52:19Z
  coverage: complete
  canonical: https://github.com/getknit/knit-spool/blob/main/CHANGELOG.md
  locale: en
---

# Knit Spool changelog

## Unreleased

### Added

- **A cap on one conversation's live subscribers** (knit-next `docs/SPOOL_PROTOCOL.md` S-6.4-6;
  ADR 2026-10.fxcs). Every message, cast and sig into a scope leaves once per other subscriber,
  and anyone who learns a scope id can subscribe, so one client opening many connections could
  multiply a scope's egress without bound. `SPOOL_MAX_SCOPE_SUBSCRIBERS` (default 64, at least 2)
  caps it: a `sub` that would take a scope past the cap is answered `err quota` with its `q` and
  scope, which clients already park and retry later, and the rest of the batch is answered as usual.
  A commons room is exempt, and so is a member re-subscribing to a scope it holds. Reloadable,
  immediately; a lower cap closes nobody already subscribed. New metric
  `knit_spool_subs_crowded_total`. No record, error code or `hello` key changed. The development
  version moves to `0.9.0-dev.2` with the new variable.
- **A bind address** (`SPOOL_BIND`, default `0.0.0.0`; ADR 2026-11.zmc3). A Spool that terminates
  TLS on the same box, an appliance such as a router, can keep its plaintext listener on
  `127.0.0.1` instead of every interface. A literal IPv4 or IPv6 address only; a name refuses to
  boot. Boot-only. The first startup line and `knit-spool check` now also name the runtime (`jvm`,
  or `native` for a GraalVM native image; ADR 2026-11.bxce). The development version moves to
  `0.9.0-dev.3` with the new variable.
- **A native aarch64 binary** (ADR 2026-11.bxce). Every release now also ships
  `knit-spool-<version>-linux-aarch64-musl.tar.gz`, a GraalVM native image of the daemon built on
  musl, for boxes with no JVM: OpenWrt on the OpenWrt One first, Alpine on any 64-bit Arm host. It
  needs the host's `zlib` and nothing else, keeps `libsqlitejdbc.so` beside it, caps its heap at
  128 MB unless `-Xmx` says otherwise, and reports `native` on its first log line. Built and proved
  on arm64 runners against the full conformance suite; the JVM dist and the container images stay
  the reference.
- **An OpenWrt package** (ADR 2026-11.zmc3). Stable releases attach an `.apk` (OpenWrt 25.12) and
  an `.ipk` (24.10) that install that binary as a procd service: the box side in
  `/etc/config/knit-spool`, every other setting in `/etc/knit-spool/env`, which is the daemon's
  reload file, so `service knit-spool reload` is a `SIGHUP`. Loopback by default behind an
  `nginx-ssl` snippet the package installs; the store on a disk, or in memory.

### Changed

- **The shipped nginx configs require hybrid post-quantum TLS** (ADR 2026-12.6tee). `deploy/nginx.conf`
  and the OpenWrt package's server block now set
  `ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1`, so a recording of a Spool's traffic
  (scope ids, the token, tickets) stays sealed against a future quantum computer. X25519 and P-256
  clients still connect. It needs nginx built with OpenSSL 3.5 or later. On an older one, such as
  Debian 12's 3.0, nginx now refuses to start instead of quietly serving classical TLS; `HOSTING.md`'s
  new "Post-quantum TLS" section lists the ways out and an `s_client` check. Caddy 2.10 and later
  and the pinned coturn image already offered the group by default, so their configs only gain a
  comment. `SECURITY.md` gains a section on what a recording kept for a quantum computer would expose.
- **GraalVM native build tools 1.1.20.** The rest of this round of updates shipped in 0.8.1.
- **The serialization plugin applies to every module.** The record codec inlined into `:daemon`
  and `:conformance` now compiles to `T.serializer()` instead of a reflective lookup by type. No
  behaviour changes on the JVM; it is what lets the native image find every serializer at build
  time, and `NoReflectiveSerializerLookupTest` keeps it so.
- **`kotlin-reflect` is no longer on the daemon's classpath** (ADR 2026-11.bxce). Ktor's server
  core declares it and the daemon never called it; with it present every `typeOf<T>()` went
  through kotlin-reflect's classpath probing, which a native image built with strict registration
  refuses. The dist archives and the image lose one jar; behaviour on the JVM is unchanged, and
  the same test keeps it off.

## [0.8.1](https://github.com/getknit/knit-spool/releases/tag/v0.8.1) — 2026-11-26T10:52:19Z

> A security maintenance release. The images are rebuilt on Temurin 21.0.13.1, which fixes
> CVE-2026-114938 ("Java4Shell"), a heap overflow in the JVM's AVX-512 Base64 decoder on x86-64
> hosts with AVX-512 VBMI. The Spool only decodes base64 in its own configuration and command-line
> tools, never from the network, but every image before this one ships the affected JVM. The wire
> and the environment contract are unchanged from 0.8.0, so a 0.8.0 Spool upgrades in place.

### Changed

- **Dependencies updated.** Ktor 3.6.2, kotlinx.serialization 1.13.0, Logback 1.6.8 and
  sqlite-jdbc 3.54.1.0 (SQLite 3.54.1); the build runs on Gradle 9.9.2. The wire is unchanged: the
  spec vectors still match byte for byte.

### Security

- **The images carry Temurin 21.0.13.1** (CVE-2026-114938). An operator who cannot move to this
  image yet can start the JVM with `JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics`, which takes the
  affected code path out of use.

## [0.8.0](https://github.com/getknit/knit-spool/releases/tag/v0.8.0) — 2026-10-28T11:49:25Z

> The signal release. Typing indicators cross a Spool now, for every phone: a new `sig` record is
> fanned out live to a conversation's other members and never stored, and no ticket gates it, so
> phones without one get them too. Pre-1.0, so every interface below is still subject to change. The
> wire change is additive: a new optional `hello` key and a record that only a client told of it
> sends, and that an older client skips. What an operator sees move: **signals are on by default**,
> and **a Spool that sets `SPOOL_MAX_RECORD` below 8704 must lower `SPOOL_MAX_SIG`, or it refuses
> to start**. A 0.7 Spool on the default record size upgrades in place.

### Added

- **Signals: typing cues relayed live, never stored, and open to every phone** (knit-next
  `docs/SPOOL_PROTOCOL.md` §7.8, `ba26a7904`; ADR 2026-10.2q49). `hello` carries `sig: { maxBytes, rate }`, and
  a new `sig` record goes to every other subscriber of its scope, with casts' lane rules: no `q`, never
  answered, never struck, never stored, and never counted toward the slow-consumer close. Unlike a
  cast, no ticket gates a sig, whatever `SPOOL_TICKET_GATES` says, so phones without a ticket get
  typing indicators over the Internet too. **On by default**: `SPOOL_RATE_SIGS` (2 a second per
  connection, burst 4×, one address 8× that), `SPOOL_MAX_SIG` (8 KiB) and the Spool-wide
  `SPOOL_RATE_SIGS_TOTAL` (200), budgets apart from the casts'. All reloadable, and
  `SPOOL_RATE_SIGS=0` turns signals off and stops them on live connections at once. Metrics
  `knit_spool_sigs_total`, `knit_spool_sigs_fanned_total` and `knit_spool_sigs_dropped_total{reason}`,
  and `sigs=+N` on the status line. New conformance checks `sig-advertised`, `sig-fanout`,
  `sig-silent-refusal` and the advisory `sig-rate`. A client that predates signals skips the record.
  A Spool that sets `SPOOL_MAX_RECORD` below 8704 must set `SPOOL_MAX_SIG` to fit, or it refuses to
  start. `0.8.0-dev.2` was the first development build to read the three variables.

## [0.7.0](https://github.com/getknit/knit-spool/releases/tag/v0.7.0) — 2026-10-26T07:43:54Z

> The rotation release. Rotating a commons room, which is how an operator removes a member, is now
> a `SIGHUP` instead of a restart: only that room's members reconnect, and every other room and
> private conversation stays connected. Boot and `knit-spool check` now read `SPOOL_RELOAD_FILE`
> too, so a restart keeps what the last reload installed instead of reverting it. Pre-1.0, so every
> interface below is still subject to change. No record changes on the wire. One thing an operator
> sees move: **an existing reload file is now applied at boot, and one that cannot be read stops the
> boot**, under *Changed*. A 0.6 Spool with no reload file, or a current one, upgrades in place.

### Added

- **Commons rooms reload on `SIGHUP`, so rotating one no longer restarts the Spool.** Put a room's
  new id in `SPOOL_RELOAD_FILE` and send `SIGHUP`: the Spool creates the new room before any
  `hello` lists it and closes only the connections in the old room, with `1001`. Those members
  reconnect to a `hello` that no longer lists it, and every other room and private conversation
  stays connected. Adding or removing a room works the same way. So does a change to a room's
  bounds or `SPOOL_COMMONS_<n>_ATTACH`, which closes that room's members because their `hello` told
  them the old values. A rename or a new push budget closes nobody. `SPOOL_COMMONS_RATE_TOTAL`
  reloads with the rooms. If the store has no slot for a new room (`SPOOL_MAX_SCOPES` full, nothing
  bare to reclaim), every room stays as it was and the rest of the reload still applies. Follows
  knit-next spec S-7.4-21 (knit-next `0f8049cb8`; ADR 2026-10.hs75).

### Changed

- **Boot and `knit-spool check` read `SPOOL_RELOAD_FILE` too, layered over the environment as a
  reload does.** Before, a restart fell back to the environment for every line the file set, so a
  room rotated through the file came back as the old room, and a token promoted there reverted. A
  missing file is no overrides. An unreadable one now stops the boot instead of being ignored, and
  boot-only lines in the file take effect at the next boot (ADR 2026-10.hnqs).
- **A blank `SPOOL_COMMONS_RATE_TOTAL=` reads as unset,** as a room's id does, so a reload file can
  remove the last room the environment set.
- **A `SIGHUP` that names a boot-only setting logs it as `… needs a restart — ignored`,** and the
  reload's summary line reports what is now running rather than what the file asked for.

## [0.6.1](https://github.com/getknit/knit-spool/releases/tag/v0.6.1) — 2026-10-26T01:37:23Z

> A maintenance release for the conformance CLI and the shipped dependencies. A run over `wss://`
> no longer loses checks to faults in Ktor's TLS client, and a connection reset no longer ends a
> run, so a Spool that conforms no longer comes back inconclusive. The daemon and the CLI ship
> Logback 1.6.6, with seven CVE fixes, none of them reachable from the `logback.xml` this repo
> ships, and build on Kotlin 2.4.21, Ktor 3.6.0 and Gradle 9.8.2. The wire and the environment
> contract are unchanged from 0.6.0, so a 0.6.0 Spool upgrades in place.

### Changed

- **Dependencies updated.** Kotlin 2.4.21, Ktor 3.6.0, kotlinx.coroutines 1.11.0,
  kotlinx.serialization 1.12.0, sqlite-jdbc 3.53.4.0 (SQLite 3.53.4) and Kover 0.9.11. The build
  runs on Gradle 9.8.2, which fixes three advisories in Gradle's own daemon and repository
  handling. The wire is unchanged: the spec vectors still match byte for byte. Jansi is no longer
  shipped, since Ktor's server core stopped pulling it in.

### Fixed

- **Conformance runs over `wss://` no longer lose checks to TLS faults.** Ktor's CIO TLS client
  corrupts a buffer pool its connections share when one of them closes, so a later connection
  failed to open. The failures were `Invalid TLS record type code`, `Failed requirement.` and
  null pointers from inside the TLS code. Each one turned a check into an error and the run into
  an inconclusive exit 3 against a spool that conformed. The runner now uses the JDK's own
  WebSocket and TLS, over `ws://` too, so CI runs the engine that ships, and a new test covers
  `wss://`. A connection that dies under a send is no longer read as the spool closing it with
  1000 or 1006.
- **A connection reset no longer ends a conformance run.** ktor reports a write to a socket the
  spool has reset as a cancellation, and the runner rethrows cancellation, so one reset stopped
  the whole run instead of failing one check. It is now a transport error on that check, outside
  the tally. The reverse holds too: a timeout or cancellation from outside a receive is no longer
  reported as that receive's own timeout.
- **`rate-limit` no longer loses its `err rate` to a 4003.** A spool may strike the blast out and
  reset the connection before the `err rate` is read, and the reset takes the unread record with
  it. A blast that dies with none read is now repeated once on a fresh connection, with at most
  four pushes unanswered. That is too few strikes for this repo's daemon to close on. The first
  blast stays unbounded, so a distant spool with a generous budget still trips. Found when the
  0.6.0 release build's self-test lost its run to such a reset.

### Security

- **Logback 1.6.6, from 1.5.18.** The daemon and the conformance CLI ship Logback, and 1.5.18
  predates seven CVE fixes: CVE-2025-11226, CVE-2026-1225, CVE-2026-9828, CVE-2026-10532,
  CVE-2026-13006, CVE-2026-19880 and CVE-2026-104721. They are in conditional configuration,
  configuration-file parsing, deserialization, the status servlet and `SiftingAppender`. The
  `logback.xml` files this repo ships are a single console appender and use none of those, so
  none of the fixes is reachable from the shipped configuration.

## [0.6.0](https://github.com/getknit/knit-spool/releases/tag/v0.6.0) — 2026-10-25T22:40:15Z

> The scale-out release. One Spool can run up to eight commons rooms, each with its own invite,
> bounds and push budget under a spool-wide one, and `knit-spool commons-invite` prints the link
> that joins a room in one tap. It can sign for up to four TURN servers, one per host, and a phone
> asks for the one nearest it. The sweeper and new-scope admission no longer walk every scope, so
> a Spool with hundreds of thousands of scopes stops pausing delivery once a period. Pre-1.0, so
> every interface below is still subject to change. The wire is additive only — `hello` gains
> `rooms` and `turnHosts`, `turnreq` an optional `host` — and every new setting is off by default,
> so a 0.5.0 client and a 0.5.0 Spool's environment both carry over unchanged. Two things an
> operator sees move: **a Spool with no `SPOOL_TOKEN` no longer puts room names in `hello`**, and
> the TURN issuance counters gain a `server` label, so a dashboard on the unlabelled name needs a
> `sum`. Both are under *Changed*.

### Added

- **Up to eight commons rooms per Spool** (spec §7.4 as amended 2026-10-24, knit-next
  `da6a4355e` and `058d10e02`; ADR 2026-10.5cwn). The first room is `SPOOL_COMMONS_*` as before;
  rooms two to eight are `SPOOL_COMMONS_2_*` through `SPOOL_COMMONS_8_*`, each with its own
  invite, pinned bounds, attachment switch and push budget. `hello` gains `rooms`, one entry per room led by a `tag`, the
  first eight bytes of `SHA-256("knit/spool/v1/commons-tag" ‖ scopeId)`, so a member finds its
  room without the Spool publishing an id; `commons` stays and repeats the first room for clients
  that predate rooms. `SPOOL_COMMONS_RATE_TOTAL` bounds every room's pushes together (default 40/s,
  or the largest room's own budget if higher); a push one budget refuses is not charged to the
  other. Boot refuses rooms that together exceed `SPOOL_MAX_BYTES`, share an id, or are numbered
  without a first room, and warns when a room's `TTL_MS` differs from the first room's, which older
  clients would read as a rotated room. Rooms stay boot-only. The commons metrics gain a
  `room="<n>"` label, the throttle count a `budget="room|spool"` one, and the status line's
  `commons=` field lists each room, comma-joined. The conformance CLI's `--commons-invite` repeats,
  once per room. `0.6.0-dev.2` was the first development build to read the numbered rooms.
- **`knit-spool commons-invite --url … --name …` prints the relay invite link**,
  `https://getknit.app/r#…`, which joins the Spool and the room in one tap (knit-next
  `docs/RELAY_INVITE.md`). A private Spool's token goes into the link from `--token-file`, never
  from the command line. `--room <n>` prints the variable names for room *n*.
- **Up to four TURN servers per Spool, and a phone picks the nearest** (spec S-7.6-48 to
  S-7.6-50, knit-next `a2c197c5a`; ADR 2026-10.u5f4). Server 1 is `SPOOL_TURN_SECRET` and
  `SPOOL_TURN_URLS` as before; servers 2 to 4 are `SPOOL_TURN_2_SECRET` and `SPOOL_TURN_2_URLS`
  through `_4_`, each with its own secret, numbered with no gap, and boot-only like every TURN
  setting. `hello` gains `turnHosts`, the `host:port` of each server's UDP URL in server order,
  and `turnreq` an optional `host`: the Spool signs with that server's secret and answers with
  its URLs only, and an absent or unknown `host` gets server 1, so clients that predate it keep
  today's server. The lifetime and every TURN budget stay shared, whichever server is asked for.
  With two or more servers, boot refuses a server whose URLs name more than one host, two servers
  on one host, and a server with no `turn:` URL over UDP; one server keeps every URL list it was
  accepted with. The conformance suite gains `turn-hosts-select`. `0.6.0-dev.3` was the first
  development build to read servers 2 to 4.

### Changed

- **`knit_spool_turn_issued_total` and `knit_spool_turn_issued_ticketed_total` carry a
  `server="<n>"` label**, one series per configured TURN server, rendered from zero. A query on
  the unlabelled name needs a `sum`. The ticketed twin is no longer rendered on a Spool with a
  ticket key and no TURN, where it could only ever read 0. The boot line's `turn=` and
  `turnSecret=` fields list each server, comma-joined, and read as before with one.

- **A Spool with no `SPOOL_TOKEN` leaves room names out of `hello`** (spec S-7.4-19). Anyone who
  connects reads `hello`, so a room's name there was public; it now reaches members through the
  invite link. `SPOOL_COMMONS_NAME` still applies behind a token, and the boot log says which.
  Members who already joined keep the name their client stored.

### Fixed

- **The sweeper no longer pauses delivery once a period.** Expiry ran as one pass over every
  scope with the store held throughout, so every push, sub and pull waited out a stall that grew
  with the scope count, about 7.6 s a minute at 256,000 scopes. It now sweeps 512 scopes per store
  call and lets queued records run between calls, skips scopes with nothing to expire, and writes
  back only the rows it changed. A scope with nothing due no longer costs a write every period.
  Dropping idle empty scopes runs in batches the same way.
- **A new scope no longer costs a pass over every scope.** A persistent store counted all its
  scopes for each new one, and at `SPOOL_MAX_SCOPES` walked every scope looking for an empty one
  to evict, even to refuse. That walk was ~17 ms at 100,000 scopes on a fast disk. The count is now
  kept as scopes come and go. The search for an empty scope runs on an index of empty scopes, so
  a full spool whose scopes all hold frames refuses at once.

## [0.5.0](https://github.com/getknit/knit-spool/releases/tag/v0.5.0) — 2026-10-23T02:59:11Z

> The rename release. A ticketed Spool can answer to two names while it moves from one to the
> other: `SPOOL_TICKET_AUDIENCE_ALIAS` accepts tickets minted for the old name beside the new, and
> the conformance suite checks it. The coturn entrypoint runs on a TURN box of its own, reading its
> certificate from files such as certbot's and serving `turns:` on a port of its choosing, and a
> certificate renewal can no longer hand coturn a certificate without its key. Pre-1.0, so every
> interface below is still subject to change. Nothing on the wire changes and every new setting is
> off by default: a 0.4.0 client talks to a 0.5.0 Spool as before, and a 0.4.0 Spool's environment
> carries over as it is.

### Added

- **Experimental: renaming a ticketed Spool, `SPOOL_TICKET_AUDIENCE_ALIAS`** (ADR 2026-10.zprp). A
  second host name a ticket's `aud` may give, beside `SPOOL_TICKET_AUDIENCE`, so a Spool that
  answers to its old and new names during a rename accepts tickets minted for either. A lowercase
  host name, refused without the key and the audience or when it repeats the audience; reloadable,
  read by every `ent`, and reported as `ticketAudAlias`. Never announced in `hello`. One account
  can hold a ticket for each name while the alias is set, and so two pseudonyms and twice the
  per-holder budgets. `0.5.0-dev.2` was the first development build to read it.
  Specified in knit-next `docs/SPOOL_PROTOCOL.md` §7.6 (S-7.6-14, S-7.6-47). New conformance check
  `ent-audience-alias`, run with `--ticket-audience-alias`.

- **The coturn entrypoint runs on a TURN box of its own.** `deploy/coturn/entrypoint.sh` takes three
  opt-in settings for a box with no Caddy: `TURN_CERT_FILE` and `TURN_KEY_FILE` (both or neither)
  name the certificate and key to serve, such as certbot's `live/` files, in place of Caddy's, and
  until both exist it runs plain and polls; `TURN_TLS_PORT` moves `turns:` off 5349, and a port below
  1024 binds before turnserver drops root. Unset, nothing changes. The overlay passes none of them.

### Fixed

- **A certificate renewal can no longer load a mismatched pair.** Caddy and certbot write the
  certificate and the key one after the other, so a poll between the two could hand coturn one
  without the other. The relay now fingerprints both files and installs a change only once it has
  held still for 5 s; one still moving waits for the next poll. A key that changes without its
  certificate now counts as a renewal too.

## [0.4.0](https://github.com/getknit/knit-spool/releases/tag/v0.4.0) — 2026-10-19T10:26:28Z

> The calls release. A Spool can now back Knit's voice calls and walkie-talkie, all of it
> experimental and off by default: coturn REST credentials behind `SPOOL_TURN_SECRET`, with a
> hardened coturn overlay to run beside it; a credential-free STUN list; and casts, a
> walkie-talkie's chunks fanned out live and never stored. Ed25519 entitlement tickets from an
> outside issuer can gate TURN, casts and attachment uploads, with budgets per holder, a size cap,
> and a second key for rotating the first. Every Spool, ticketed or not, gains a database file that
> gives freed space back and empty scopes that no longer hold `SPOOL_MAX_SCOPES` slots for ever,
> and a new scope behind proof-of-work costs one rate-limit token instead of two. Pre-1.0, so every
> interface below is still subject to change. The wire is additive only — new records and optional
> `hello` fields, each behind a setting that is off by default — so a 0.3.0 client talks to a 0.4.0
> Spool unchanged. **A persistent store is converted on the first boot**: one `VACUUM` switches it
> to incremental auto-vacuum and needs about twice the live data free in the data directory; with
> too little room it warns and boots as before. Read the *Fixed* entries before upgrading a Spool
> with a `SPOOL_DATA_DIR`.

### Added

- **Experimental: TURN credentials for Knit voice calls** (knit-next
  `docs/SPOOL_PROTOCOL.md` §7.6).
  With `SPOOL_TURN_SECRET` set, `hello` carries `turn: true`, and a connection holding any
  subscription can send `turnreq` for a `turncred`: coturn REST credentials (`<exp>:<random>`,
  `HMAC-SHA1`) for the URLs in `SPOOL_TURN_URLS`. The request names no scope. Budgeted per connection
  and per address by `SPOOL_TURN_RATE`, refused with `err rate` but never struck; off, `turnreq`
  draws `err malformed` and `hello` is byte-identical to before. Boot-only, never logged, and counted
  in `knit_spool_turn_issued_total`. New conformance checks `turn-requires-sub`, `turn-cred-shape`
  and `turn-hmac` (the last with `--turn-secret-file`). `deploy/docker-compose.turn.yml` runs a
  digest-pinned coturn 4.18.0 beside the Spool on host networking: `turns:` on 5349 from Caddy's
  certificate with in-place renewal, every capability dropped but five, a read-only root, and a
  `denied-peer-ip` list covering loopback, private, link-local and CGNAT ranges. Credentials live 5
  minutes by default (coturn checks expiry only at allocation), and `TURN_*` caps bound the relay:
  3 allocations per credential, 100 in all, 16000 B/s per session, 12.8 Mbps for the box (the pool
  is exactly 100 × 16000, since coturn reserves the per-session rate for every allocation), and relay
  ports 49160–49999.
- **Experimental: entitlement tickets and a STUN list** (knit-next `docs/SPOOL_PROTOCOL.md`
  §7.6; ADR 2026-10.bxsg). `SPOOL_STUN_URLS` puts credential-free `stun:` URIs in every `hello`, so
  a phone with no TURN can still be reached through a paying peer's relay. `SPOOL_TICKET_KEY` and
  `SPOOL_TICKET_AUDIENCE` add `ent: true` to `hello` and a new `ent` record carrying an Ed25519
  ticket; on such a connection `turnreq` needs a live ticket (else the new `err ticket`, with a
  reason in `msg`), needs no subscription, and yields a username whose suffix is derived from the
  ticket's pseudonym, so coturn's `user-quota` counts each holder. All reloadable. `knit-spool
  ticket-keygen` and `ticket-mint` stand in for an issuer. New conformance checks `ent-advertised`,
  `ent-foreign-key`, `ent-required`, `ent-accepts`, `ent-expired`, `ent-audience` and `stun-shape`
  (`--ticket-key-file`, `--ticket-audience`); the TURN checks present a ticket where one is needed.
- **Experimental: casts, a walkie-talkie's chunks relayed live and never stored** (knit-next
  `docs/SPOOL_PROTOCOL.md` §7.7). With `SPOOL_RATE_CASTS` above 0, `hello` carries
  `cast: { maxBytes, rate }` and a new `cast` record goes to every other subscriber of its scope. It
  never touches the store: no blob, digest, tombstone, listing or disk. A cast has no `q` and is never
  answered. A refused one is dropped and counted in `knit_spool_casts_dropped_total{reason}`, never
  struck, and never counted toward the slow-consumer close. With a ticket key, a cast needs some
  subscriber of its scope to hold a ticket with the new cast flag (bit 3, `ticket-mint --cast`), so
  one payer unlocks the scope both ways. Budgets are per connection, per address and Spool-wide
  (`SPOOL_RATE_CASTS_TOTAL`), with `SPOOL_MAX_CAST` bounding the size; all reloadable, and a rate of
  0 stops casts at once. Off by default. New conformance checks `cast-advertised`, `cast-fanout`,
  `cast-silent-refusal`, `cast-ticket` and the advisory `cast-rate`.
- **Experimental: ticket gates and uploader-paid attachments** (knit-next
  `docs/SPOOL_PROTOCOL.md` §7.6, S-7.6-22/23; ADR 2026-10.h6pt). `SPOOL_TICKET_GATES` picks which
  capabilities a ticket key gates, from `turn`, `files` and `cast`. It defaults to `turn,cast`, so a
  keyed Spool behaves as before, and `hello` names the choice in a new `entGates` beside `ent`. With
  `files` gated, an `aput` needs the uploader's own ticket with the new files flag (bit 1,
  `ticket-mint --files`). Each stored chunk is charged to that holder's daily budget,
  `min(ab, SPOOL_TICKET_ATTACH_BYTES)` (32 MiB by default; `ticket-mint --ab`), and the refusal is
  `err ticket` with its `q`, its scope and a `msg`, including the new `budget`. No other member's
  ticket pays for an upload, and `aget` is never gated. Budgets live in memory and are never logged,
  and `knit_spool_ticket_attach_bytes_charged_total` counts them. New conformance checks
  `ent-gates`, `files-ticket` and `files-receive`. The TURN, cast and attachment checks now follow
  `entGates`.

- **Experimental: a second ticket key, `SPOOL_TICKET_KEY_NEXT`, for rotating the issuer key
  without refusing anyone's ticket.** A ticket's `kid` picks which key checks it, so both are
  accepted while new tickets move to the new key. Reloadable, and a reload never touches a ticket a
  live connection already holds. The README lists the four rotation steps.

- **Experimental: a TURN budget per ticket holder, `SPOOL_TICKET_TURN_RATE`** (16 per ten minutes
  by default, 0 = off). It is keyed by the ticket's daily pseudonym, so one ticket copied to many
  addresses shares one budget, on top of the per-connection and per-address limits. Refused with
  `err rate`, never struck. The table lives in memory, is capped, and drops a holder once its
  ticket expires.

- **Experimental: a ticket can cap the size of the attachments it uploads** (knit-next
  `docs/SPOOL_PROTOCOL.md` §7.6, S-7.6-31; ADR 2026-10.h4ps). A ticket's optional `am` claim names
  the largest attachment its holder may send, in bytes of the sealed attachment, rounded down to whole
  48 KiB chunks. Where `files` is gated, an `aput` whose `total` is over it is refused `err ticket`
  with the new `msg` `size`: checked on every chunk, never a strike, and nothing is stored or charged.
  `am` only lowers a limit, so the store's own still answers `quota`, and a Spool that does not gate
  `files` ignores it. `ticket-mint --am BYTES` sets it, `knit_spool_ticket_refused_total` gains
  `reason="size"`, and `knit_spool_ticket_attach_bytes_charged_am_total` counts the bytes charged
  under tickets that carry `am`. New conformance check `files-size` (`--ticket-key-file`).

- **`knit_spool_new_scopes_quota_refused_total`**: new scopes refused `quota` at
  `SPOOL_MAX_SCOPES`, on a `sub` or on the push that recreates a shed scope. A rising count means
  the Spool is too small for the conversations reaching it.

- `knit_spool_store_file_bytes`: the SQLite file plus its write-ahead log, on disk. Absent on an
  in-memory spool.

### Changed

- **Development builds report a numbered version, `<next minor>-dev.<n>`, in place of
  `<next minor>-SNAPSHOT`.**
  It is what `GET /source`, `knit_spool_build_info` and an `edge` image's
  `org.opencontainers.image.version` label carry. `n` moves on `main` whenever the environment
  contract does — a variable added or removed, a setting moving between reloadable and
  restart-only, a changed default — so a tool that renders a spool's environment can tell from the
  label alone which variables the daemon inside reads. `EnvContractTest` fails a change that moves
  the contract without the number. It also moves by hand for behaviour no variable shows:
  `0.4.0-dev.3` was the first build that read a ticket's `am`. Builds after this release start at
  `0.5.0-dev.1`. Releases are unchanged: a tag still stamps its own version.
- **A relayed call opens fewer TURN allocations.** The TURN overlay's default `SPOOL_TURN_URLS` is
  now one URL per transport, `turn:${SPOOL_DOMAIN}:3478?transport=udp` then
  `turns:${SPOOL_DOMAIN}:5349?transport=tcp` (knit-next `docs/SPOOL_PROTOCOL.md` S-7.6-25). The plain
  `turn:…:3478?transport=tcp` URL is gone from it: a phone opened an allocation for it on every
  network on every call, and it seldom reached a network the other two missed. A deployment that
  sets `SPOOL_TURN_URLS` itself keeps exactly what it set. 3478/tcp no longer needs to be open on
  the firewall unless such a URL is added back; the daemon and the wire are unchanged.
- **The conformance suite runs in-process on every `check`.** `:daemon`'s `ConformanceSelfTest`
  boots the reference daemon on an ephemeral port and runs every check against it three ways: with
  a token, proof-of-work, a commons and moderation all on (nothing skips); the CI job's bare shape
  against the SQLite store; and non-destructive with PoW off, which exercises the runner's skip
  paths. Each run asserts the exact set of skipped checks and that nothing came back advisory, so a
  limit drifting out of a probe's reach fails the build instead of quietly turning a check into a
  skip. The checks are now counted by the merged coverage report, and the floors ratchet up with
  it. The `conformance-selftest` CI job is unchanged: it still runs the packaged binaries, which is
  what proves the artefacts.
- Tests for what the report showed had never run: `SqliteScopeStore`'s `pull`/`blob` and its
  schema-1 migration, the attachment tombstone cap on both backends, every `aput` error code over
  the wire, the boot refusal when a full store cannot hold the commons, the watermark's
  commons-only warning, `/healthz` on a dead store, the scheduled sweep and status loops, and the
  commons invite codec. Merged line coverage moves from 63% to 97%, branch from 59% to 76%.
- `:conformance`'s runner is callable: `runSuite` and `SuiteOptions` are public, and `Report`
  takes its output streams. The CLI's behaviour and exit codes are unchanged.

### Fixed

- **The SQLite file gives freed space back** (ADR 2026-10.us34). SQLite reuses freed pages but never
  truncates its file, so a spool's database stayed the size of the most it had ever held. One
  hosted spool had a 58 MB file holding 1.3 MB of live data. The store now runs
  `auto_vacuum=INCREMENTAL`, and the sweeper hands free space back once more than 4 MiB has built
  up: 8 MiB batches, up to 512 MiB per sweep, each batch a separate store call. The first start on
  an older file converts it with one `VACUUM`, which shrinks it to its live size on the spot and
  needs about twice the live data free in the data directory. The rebuild keeps its temporary copy
  there too, not in `/tmp`, so a read-only root with a small `/tmp` tmpfs does not stop it. With too
  little room it warns and boots as before.
  The write-ahead log is capped at 64 MiB between checkpoints.
- **Empty scopes no longer hold `SPOOL_MAX_SCOPES` slots for ever** (ADR 2026-10.d2zb). Only the
  byte watermark ever deleted a scope. The TTL sweep emptied scopes but kept their rows, so a quiet
  spool, which never feels byte pressure, could fill all 64 slots with conversations that had ended
  and answer every new one `quota`. A scope is now *bare* when it holds no frames, no attachments
  and no tombstones. The sweeper drops bare scopes idle past their own `ttlMs`, and a new scope at
  the cap evicts the least-recently-active bare scope before it is refused. Neither touches the
  commons or a scope a live connection subscribes to, and neither ever drops a frame. A reclaimed
  scope that comes back passes the new-scope gates (PoW, per-IP bucket) like any new one. Counted
  in the new `knit_spool_reclaims_total`.
- **A new scope on a proof-of-work Spool costs one `SPOOL_RATE_NEW_SCOPES` token, not two.** A
  client mines only when asked (knit-next C-8-4), so each new scope arrives once bare and once
  stamped, and the bare ask took a token before it was refused `err pow`: the per-address budget
  was half what it said. A stamp-less ask is now refused before the bucket, and a stamped one still
  pays before it is hashed.

## [0.3.0](https://github.com/getknit/knit-spool/releases/tag/v0.3.0) — 2026-09-16T20:56:18Z

> The hardening release. Every finding of the 2026-09-13 security review is closed: a wire id is
> checked for length before it touches anything, an attachment chunk is charged for the row it
> costs, a `sub` is bounded and metered per scope, a scope the watermark shed meets the creation
> gates again, a client is keyed by its address (IPv6 by /64) in tables that cannot grow without
> bound, `pull` and `aget` stream one payload at a time, and no log level writes the bearer token.
> Operators also gain `SPOOL_REQUIRE_MODERATION`, an `edge` image on every push to `main`, and
> compose files that pass every variable through. Pre-1.0, so every interface below is still
> subject to change. The wire is additive only — one optional `hello` field, nothing removed or
> changed — so a 0.2.0 client talks to a 0.3.0 Spool unchanged; the two shapes that now answer
> differently are ones no conforming client ever sent. **A persistent store is re-derived on the
> first boot**: attachment bytes are recounted under the 512-byte floor, and an attachment
> declaring more chunks than the quota could hold is dropped. Read the *Security* entries before
> upgrading a Spool with a `SPOOL_DATA_DIR`.

### Added

- **An `edge` image on every push to `main`.** The GitHub workflow that already ran `check` and
  the conformance suite on a default-branch push now publishes what passed: the installDist tree
  the suite exercised — not a second compile that merely should match — is layered onto the JRE
  base by `Dockerfile.dist`, exactly as a release is, and pushed to GHCR and Docker Hub as `edge`
  and as `sha-<short commit>`, multi-arch, with the same signed provenance attestation on the GHCR
  copy. `latest` and the version tags stay the release workflow's alone, so an unpinned
  `SPOOL_IMAGE` is never handed a development build. The daemon in an `edge` image reports its
  development version and the commit at `GET /source`, and the publish job refuses a tree whose
  stamp names any other commit. Main runs no longer cancel each other, either: a push that
  superseded an in-flight run used to cancel it, which would now leave the older commit with no
  image. A pull request is unaffected — it uploads nothing and pushes nothing.

- **detekt, gating in `check`, with type resolution.** Static analysis alongside ktlint, on the
  `dev.detekt` 2.0 line — the first that runs on Gradle 9 — pinned to the same version as the
  Knit app so the two repos' overlays read against the same defaults. `check` runs the
  per-compilation tasks (`detektMain`, `detektTest`), which see the compile classpath, so the
  rules that reason about types run for real rather than staying silent. The rule set is detekt's
  bundled defaults plus
  [`config/detekt/detekt.yml`](https://github.com/getknit/knit-spool/blob/main/config/detekt/detekt.yml),
  a short overlay where every departure from a default carries its reason: the line limit matches
  ktlint's, the size and complexity ceilings fit the daemon's handlers, parameter lists are
  counted without their defaults, and the conformance runner is treated as the test suite it is.
  Everything the defaults flagged that was not a misfire is fixed in code — an unused hex helper
  and an unused `when` subject are gone, the store's result hierarchies are sealed interfaces, an
  unnamed CBOR-envelope allowance, a status-line floor and a byte-unit base now have names, hex
  rendering goes through the stdlib's locale-free `toHexString()`, the conformance client no
  longer binds exceptions it only uses as signals — and the few deliberate exceptions carry a
  `@Suppress` with a reason beside the code. Both CI pipelines already ran `check`, so it gates
  there without a new job; the reports ride along as artifacts.

- **`SPOOL_REQUIRE_MODERATION`, a send-side moderation request in `hello`.** A Spool holds
  ciphertext and cannot screen a message, so an operator who answers for the people on their Spool
  had no moderation lever at all. This is the one the design allows: set the flag and `hello`
  carries `moderation: true`, asking every conforming client to run its on-device content screen —
  the text and image classifier it already runs on what it receives — on what its user *sends* into
  any scope this Spool carries, and to refuse what the screen flags with no "send anyway". Spec
  §7.5. The Spool checks nothing and must not try; a modified client can ignore the field exactly as
  it can skip any sender-side check, and what the flag buys is that every conforming client on the
  Spool refuses the same content the same way. Receiving is untouched: what a member hides or reveals
  stays their own setting.

  Strictest wins across a multi-homed conversation, because a sender seals once and pushes identical
  bytes to every Spool it knows — a per-Spool split would fork the conversation by operator. Off by
  default, and off is the absence of the field, never `false`: an unset Spool's `hello` is
  byte-identical to before, the §13 vectors are untouched, and one new vector pins the on state.
  Reloadable on `SIGHUP` for the next connection, like `SPOOL_POW_BITS`. The conformance suite
  gains an advisory `moderation-advertisement` check, and the compose files declare the variable.

### Changed

- **The compose containers are named `knit-spool` and `knit-caddy`.** Compose derives a name from
  the project and the service and appends a replica index, so the daemon came up as
  `knit-spool-spool-1` — and as `deploy-spool-1` under `docker-compose.yml`, which sets no project
  name and so was named for whatever directory you ran it in. Both now pin `container_name`, which
  is what the `docker exec` lines in `README.md` and `HOSTING.md` had already been written against:
  they said `docker exec spool`, a name nothing created. Pinning costs `--scale`, meaningless for
  one SQLite store on one volume, and makes the name host-global, so a second stack on one host
  needs its own. The project name is deliberately unchanged: it is also the volume prefix, and
  renaming it would leave an existing `knit-spool_spool-data` orphaned and start the Spool on an
  empty store. Existing deployments need `docker compose up -d` to pick the name up; the volume,
  and everything in it, is untouched.

- **Routine connection drops no longer log.** `connection dropped: ping timeout` was `INFO`, so
  the default log carried one line every time a client slept, changed network or died without
  closing — the ordinary churn of mobile peers, at a rate that scales with the fleet and buries
  the lines that mean something. It logs at `DEBUG` now. Nothing is lost: the drop was never a
  fault, the connection unwinds identically, and the status line's `conns` gauge and
  `knit_spool_connections_total` already count churn in a form you can actually read. Individual
  drops come back with a `DEBUG` override on `app.getknit.spool.server.SpoolServer` — that one
  logger, not `SPOOL_LOG_LEVEL`, which would take Ktor and the rest of the daemon with it. An
  `IOException` that is *not* a ping timeout still propagates untouched.

### Fixed

- **Every build that was not a release reported version `0.1.0-SNAPSHOT`.** The version reaches a
  build one of two ways: a tagged release passes it on the command line, and everything else falls
  back to a single literal in `build.gradle.kts`. Cutting 0.1.0 and 0.2.0 went through the first
  path, so nothing ever moved the second — and every main build since went on reporting a version
  two releases old, one that sorts *below* the release it supersedes. `GET /source` exists to
  answer "what is running", and the `commit` field beside it was correct throughout, which is what
  made the stale version worse than an absent one: the record looked answered.

  The literal is now `0.3.0-SNAPSHOT`, and `BuildInfoTest` pins it against this file — the build
  fails while the snapshot trails the newest released section here. Cutting a release renames
  `## Unreleased` to `## <version>`, which trips that check until the literal moves to the next
  release's snapshot, so the bump lands in the release commit rather than being remembered after
  it. A tag build is unaffected: it carries the tag's own version, which the release workflow
  already refuses to ship without a section here.

- **The documented way to drain or reload stopped the Spool coming back after a reboot.** Both
  `README.md` and `HOSTING.md` said `docker kill --signal=USR1|HUP <container>`, and *any*
  `docker kill` marks a container manually stopped — whatever signal it carries, and even when the
  process keeps running and the reload succeeds. `restart: unless-stopped`, which every compose
  file here ships, means "restart unless the operator stopped it", so Docker then declined to start
  the container after the next reboot: silently, `RestartCount=0` because it never tried, while
  every other container on the box came back.

  The two operations that exist to *avoid* disruption were the two that armed it, and the damage
  was invisible until a reboot that might be weeks later and look unrelated. It cost this project's
  own reference Spool 1h23m of downtime on an unattended-upgrades reboot, with Caddy up in front of
  it returning `502` the whole time.

  Both now document `docker exec <container> kill -HUP 1` (or `-USR1`), which delivers the same
  signal and touches none of Docker's stop bookkeeping. `restart: always` is deliberately **not**
  the advice: it ignores the flag at boot, but a `docker kill` still suppresses the ordinary
  restart-on-exit, so a signal that did stop the process would leave the Spool down until the next
  reboot rather than back in seconds. The signal reaches PID 1 because the daemon installs handlers
  for `HUP`, `USR1` and `TERM` — a namespace init ignores a signal raised inside it unless there is
  a handler, which is why `kill -KILL 1` from in there does nothing.

- **The shipped compose files silently dropped most of `deploy/.env`.** Compose interpolates that
  file into the compose file; it does not pass it to the container, so a variable reaches the
  daemon only if `docker-compose.tls.yml` also names it under `environment:` — and it named eight.
  Everything else an operator set there was accepted without complaint and then ignored, the daemon
  running its own default instead. Nothing failed; the setting just never happened.

  Worst of these was **`SPOOL_SOURCE_URL`**, which `deploy/.env.example` has always documented: a
  fork setting it still served upstream's repository at `GET /source`, which is the wrong answer to
  an AGPL §13 offer. Every variable added in 0.2.0 was unreachable the same way —
  `SPOOL_TOKEN_NEXT`, `SPOOL_RELOAD_FILE` and all seven `SPOOL_COMMONS_*`, so the commons could not
  be switched on from `.env` at all, and a `SIGHUP` logged `SPOOL_RELOAD_FILE` unset no matter what
  the file said.

  Every variable the daemon reads is now declared, using compose's bare `KEY:` form rather than
  `KEY: "${KEY:-}"`. It forwards the value when `.env` sets one and omits the variable entirely
  when it does not, so the daemon's own default applies and no default is duplicated here to drift
  out of step. The empty-string form would also have been a boot failure waiting to happen: every
  numeric variable rejects `""` with `must be an integer`. `SPOOL_COMMONS_MAX_BLOB` shows why the
  distinction matters — it defaults to whatever `SPOOL_MAX_BLOB` is, and a literal default would
  refuse to boot under the 1 GB overlay, which lowers `SPOOL_MAX_BLOB` to 32 KiB.

  `SPOOL_PORT` and `SPOOL_DATA_DIR` stay undeclared on purpose: compose publishes the port and
  mounts the volume, so letting `.env` move either would break the proxy or the store rather than
  configure it.

  Pinned so it cannot happen again: `DeployConfigTest` fails the build if a variable the daemon
  reads is not reachable from `.env`, if one is declared that nothing reads, or if a numeric one
  is given the empty-string form. It asks the parser whether an empty value is tolerated rather
  than keeping a list to answer that, and `deploy/` is declared an input to the test task — Gradle
  would otherwise hold the task up to date across exactly the edit the check exists to catch.

### Security

- **An off-length wire id is refused as `malformed` before it touches anything.** Scope ids, blob
  ids, attachment ids and chunk ids are `bstr32` on the wire (spec B-2-6, §7.2, §7.3), but the daemon
  never checked, and the codec cannot: a CBOR byte string of any length decodes into a `ByteArray`,
  so an empty scope or a 100 KB `aid` arrived looking exactly like a real one. Past the handler an
  id becomes a map key and a row key, copied into every dependent row, index and tombstone, while
  only `data` was metered against quota — 200 one-byte `aput`s under such an `aid` counted 200 bytes
  and wrote 82 MB — and a `sub` naming an empty or 1000-byte scope was answered with a `digest`.
  Finding F1 of the 2026-09-13 security review of `d58d1fb`.

  Every handler now checks each id first, ahead of the subscription check and the push bucket, and
  answers `err malformed` with the request's `q`. The scope is echoed only when it is itself 32
  bytes, so an oversized one is never reflected back — `err.scope` is `bstr32` too. Nothing in a
  refused record is processed: a `sub` with one bad entry subscribes none of them, and a `pull` with
  a bad id anywhere in the list, past `maxPull` included, is refused whole. No strike and no log
  line, as for every other in-band `malformed`. A record that could never be stored spends no push
  token and never reaches the store thread.

  **One visible change:** a `push` whose `blobId`, or an `aput` whose `cid`, is not 32 bytes long
  now answers `malformed` rather than `bad_id`; `bad_id` still means a 32-byte hash that does not
  match `data`. No conforming client ever sent one, and the §13 vectors are untouched. `ID_BYTES` in
  `:protocol` names the length for the daemon, the tests and the conformance suite, which gains
  `sub-off-length-scope` — an advisory check that a 31-byte scope is answered with an `err`, not a
  `digest`, on a connection that keeps working. Pinned by `IdLengthTest`.

- **Every attachment chunk row is charged at least 512 bytes.** The attachment quota counted payload
  bytes, and a one-byte chunk is not one byte: it is a header row, a chunk row and an index entry,
  about 390 B of SQLite file (measured: 3,000 one-byte `aput`s were 3,000 B counted and 1,144 KiB
  of file) and the same order of heap on the in-memory store. Frames are count-capped by
  `maxFrames`; attachments had no count cap, so the 16 MiB default `SPOOL_MAX_ATTACH_BYTES` admitted
  about 16 million rows — some 6 GB of file — per scope before `quota` fired, and `SPOOL_MAX_BYTES`
  saw 16 MiB of it. Finding F7 of the same review, and the one that survives the id fix above.

  Every chunk is now charged `max(size, 512)` at the put, the drop and the boot recompute, in both
  stores, which bounds a scope at `SPOOL_MAX_ATTACH_BYTES / 512` chunk rows (32,768 at the default)
  and the Spool at `SPOOL_MAX_BYTES / 512`, without a new variable. A conforming client never
  notices: only an attachment's last chunk can be shorter than the structural 48 KiB, so the charge
  moves by at most 511 bytes per attachment, never for a full chunk, and two maximal 8 MiB
  attachments still fit the default.

  **This changes what the store counts, not its schema.** There is no migration: the first boot
  after the upgrade re-derives every scope's `attach_bytes` under the new rule, and the `live=`
  figure in the status line and `knit_spool_live_bytes` move with it — by at most 511 bytes per
  stored attachment on a Spool that has only ever seen conforming clients. If that carries the
  total over `SPOOL_MAX_BYTES`, the watermark sheds at the first sweep exactly as it would for any
  other growth. Pinned by the store contract tests on both backends (a one-byte chunk charges 512;
  tiny attachments evict and refuse at the row cap; expiry, refusal and shed release the charged
  amount), a SQLite test that a pre-floor `attach_bytes` column is healed on reopen, and a server
  test that two one-byte chunks trip a 1,000-byte watermark.

- **An `aput` declaring more chunks than the quota could hold is refused `quota` before its first
  chunk is stored.** The store accepted any `total ≥ 1`, and every later `ahave` for that `aid`
  allocated a presence bitmap of `⌈total / 8⌉` bytes on the single store thread and sent it back:
  a client-chosen `total` of 80,000,000 turned an 80-byte request into a 10 MB `ahas` costing
  125 ms of the thread every other connection shares, `Int.MAX_VALUE` wrapped the `Int` arithmetic
  into `NegativeArraySizeException` — `err internal` and a stack trace per request, 50 a second per
  connection into a log the plain compose file never rotates — and anything between asked for more
  than a 192 MiB heap holds. Finding F2 of the same review.

  Chunking is structural: §4.5 fixes `total = ceil(|A| / aChunkBytes)` with `aChunkBytes = 49152`
  (C-4.5-3), so a `total` above `⌈SPOOL_MAX_ATTACH_BYTES / 49152⌉` — 342 at the default — describes
  an attachment larger than the whole quota, one that "cannot fit the budget even alone" and that
  S-6.5-3 says to refuse `quota`. Both stores now do, first among the cheap rejections and ahead of
  the hash, reaching the verdict the byte quota would have reached at the last chunk before the
  first one exists. `A_CHUNK_BYTES` in `:protocol` names the constant; `HardLimits.maxATotal`
  derives the bound from the quota, so there is nothing new to declare, document or reload, and the
  bitmap arithmetic is bounded by construction — every stored `total` is at most `maxATotal`, which
  is 43,691 even at a quota of `Int.MAX_VALUE`, so `(total + 7) / 8` cannot wrap. No conforming
  client is touched: its `total` is at most the bound by definition.

  **This changes what an upgraded SQLite store holds.** A Spool that ran before this fix may hold a
  header carrying whatever `total` a client chose; on its first boot the daemon drops every
  attachment declaring more than `maxATotal` chunks — header and chunks, no tombstone, since nothing
  conforming wrote it and `ahave` should answer absent rather than dead — logs one WARN naming the
  count, and re-derives `attach_bytes` from what remains. The same drop covers an operator lowering
  `SPOOL_MAX_ATTACH_BYTES` below an existing attachment's chunk count: it could never complete. The
  conformance suite gains `aput-total-over-quota`, an advisory check that an `aput` declaring
  `2³¹−1` chunks is answered with an `err` carrying `q` on a connection that keeps working, and
  `attachment-get-truncated` skips itself on a Spool whose quota cannot admit the `maxAget + 2`
  chunks it declares. Pinned by `AttachmentTotalTest` (each refused `total` answers `quota`, leaves
  presence absent and the store empty, and never reaches the guarded catch-all), the store contract
  tests on both backends, `HardLimitsTest` for the derivation, and a SQLite test that a header set
  to `Int.MAX_VALUE` is dropped on reopen.

  The catch-all that turns a handler failure into `err internal` now writes its stack trace at
  most once a minute and counts the failures in between onto the next trace's line. A failure a
  client can provoke arrives at the record rate into a log the plain compose file never rotates,
  which made the overflow above a disk-filling primitive as well as a crash; the sample loses
  nothing an operator acts on, since every failure still answers `err internal` and every one is
  counted in `knit_spool_errs_total{code="internal"}`. Pinned by `GuardedTest`: five failures in one
  window are five answers and one trace, and the next window's trace says `4 more`.

- **A `sub` is bounded at `maxScopes` entries and charged one record token per scope.** The record
  bucket took one token per record at the dispatch loop, and a `sub` carried as many scopes as fit
  `SPOOL_MAX_RECORD` — about 1,600 at the default — each a store transaction (the unknown-scope
  check, then the row read, sweep and write of the subscribe) plus a `digest`, on the one store
  thread every connection shares. Measured: 2,000 entries in one 160 KB record, 747 ms of store
  time for one token; at 50 records a second one connection could demand some 35 seconds of store
  time per second, and every other connection's pushes, pulls and health checks queued behind it.
  No PoW involved: the scopes already existed. Finding F3 of the same review.

  A `sub` naming more scopes than `maxScopes` — the Spool's advertised total, which a conforming
  client batches under — or naming a scope twice, which leaves S-6.2-2 no "most recent declaration"
  to apply, is now `malformed`, refused whole ahead of any token or store hop exactly as an
  off-length id is. Within the bound, every scope past the first spends a record token before its
  store work, so a record's cost is its entry count; once the bucket is dry the rest of the record
  answers `err rate` per scope with `retryMs`, and the scopes before it stand. Partial on purpose: a
  client drops a scope from its table on a scoped `err` and re-subs it on its next round, so it
  converges even on a Spool whose burst is below its batch, where a whole-record `rate` would loop
  for ever. No conforming client notices: its batch is at most `maxScopes` entries, under the burst
  of 4 × `SPOOL_RATE_RECORDS` at every default.

  **Two visible changes.** A client that sent more than `maxScopes` entries in one record was
  answered per entry — digests, then `quota` — and now gets one `malformed`; no conforming client
  ever sent one. And a record refused for rate strikes the abuse window once, whichever bucket
  refused it, where the new-scope bucket used to strike once per scope: a fresh address whose first
  `sub` named more new scopes than the `SPOOL_RATE_NEW_SCOPES` burst (24 at the default) was closed
  4003 at the eighth refusal, one record into a session that had never been told to slow down, and
  the handler then kept writing into the closed session. A strike is evidence of a client ignoring
  backpressure; one record has had none to ignore. The conformance suite gains `sub-over-max-scopes`
  and `sub-duplicate-scope`, advisory checks that each shape is answered with a single `err` echoing
  `q` on a connection that keeps working. Pinned by `SubEntriesTest`: the cap is exact, the
  duplicate is refused whole, twelve entries on a one-per-second bucket are four digests and eight
  scoped `err rate` with the connection open afterwards, and the same twelve against a dry
  new-scope bucket strike once — all four fail against the unbounded handler.

- **A `sub` for a scope the watermark has shed meets the creation gates again.** The gates — the
  per-IP new-scope bucket and PoW — ran for a `sub` only when the scope was new to *this
  connection*: once subscribed, a later `sub` for it skipped them even after the watermark had
  shed the scope and the store reported it unknown, and the subscribe then recreated it. Scope
  recreation ran at the record rate (50 a second) instead of `SPOOL_RATE_NEW_SCOPES` (6 a minute)
  and paid no work, so a client that had paid once for a set of scopes could keep re-creating them
  after each shed and keep the watermark shedding other people's conversations. The push and aput
  recreate paths already asked the store, as S-6.2-9 requires. Finding F4 of the same review, and
  the gap in the 0.1.0 line "stateless PoW on SUB and on the shed-scope PUSH-recreate path".

  The `sub` path now asks the store too: a scope the store does not hold meets the gates whatever
  the connection remembers, exactly as the push that would recreate it. A stamp already accepted
  today for that scope still passes through the `(scope, day)` cache (S-6.4-3), so an honest client
  re-subscribing after a shed pays nothing new; an unstamped re-sub is `err pow`, and either way
  the new-scope bucket is charged. A bounds refresh on a scope the store still holds skips the gates
  as before, for one extra store hop that the entry's own record token now pays for. The commons
  is untouched: it is pinned against the watermark and never unknown. Pinned by `PowGateTest` (an
  unstamped re-sub of a shed scope is `err pow` and recreates nothing; stamped, it recreates through
  the cache; a still-held scope refreshes with no stamp) and `RateAndWatermarkTest` (the re-sub
  spends a new-scope token) — the two shed cases fail against the short-circuit.

- **Accepting a connection no longer resolves the client's name, and an IPv6 client is keyed by
  its /64.** The per-IP limits — the connection cap and the new-scope bucket — were keyed on
  `origin.remoteHost`, which Ktor's CIO engine implements as `InetSocketAddress.hostName`: a
  reverse DNS query and a forward confirmation, blocking the accepting worker, for every
  connection before its session was served. Accept latency was tied to the operator's resolver, a
  client whose reverse zone black-holes queries could make each of its connections cost a resolver
  timeout of worker time, and a blinded relay was sending every client address to its resolver
  and on to the client ISP's PTR servers — on a private Spool too. Where a name came back, the
  limits were keyed on it. The lookup ran whenever `SPOOL_TRUST_PROXY` was off, the default, and
  behind a trusted proxy for any request that arrived without `X-Forwarded-For`. Finding F5 of
  the same review, and the /64 half of F9.

  The key is now `clientKey` of `origin.remoteAddress`: the address literal, never a name, and
  nothing in the daemon resolves one. An IPv4 client is its address. An IPv6 client is its /64,
  because a host owns every address in its on-link prefix and rotates through them by design
  (SLAAC privacy extensions), so a per-address cap on IPv6 was no cap at all; a /64 is the unit a
  network hands one subscriber, the way one IPv4 address is. An IPv4-mapped address is the IPv4
  client it wraps, a zone id is dropped, and a string that is not an address literal — a proxy
  that forwarded a name — is keyed as it came. Behind a trusted proxy nothing moves: Ktor's
  `XForwardedHeaders` sets `remoteAddress` to the same appended hop.

  **One visible change:** `SPOOL_MAX_CONNS_PER_IP` and `SPOOL_RATE_NEW_SCOPES` now apply to a
  whole IPv6 /64. A prefix shared by many clients meets the same knob carrier-grade NAT already
  does, and the tiny overlay's 256 was sized for that. Pinned by `ClientAddressTest`, through a
  counting `InetAddressResolverProvider` the test suite now registers in front of the JDK's
  resolver: two accepted connections make zero lookups (they made two against `remoteHost`), two
  forwarded addresses in one /64 share a connection cap of one while a neighbouring /64 and an
  IPv4 address do not, and a forged `X-Forwarded-For` without `SPOOL_TRUST_PROXY` changes nothing.
  `ClientKeyTest` covers the spellings — compressed, uncompressed, upper-case, zoned, mapped — and
  that an unparseable string comes back as written with the lookup counters still.

- **A text frame is malformed traffic and is charged as such.** A record is one CBOR record per
  *binary* message (B-7.1-4), and the receive loop skipped any other data frame before the record
  bucket saw it. Ktor reassembles a text frame up to the same `maxRecord + 1 KiB` cap as a binary
  one, so a client could send frames of that size at line rate with bandwidth as the only cost —
  200 text frames of 4 KB against a two-per-second bucket, then a `sub`, and the `sub` was served
  with no `err rate` and no strike. Nothing was stored, so this burned CPU and allocation rather
  than bypassing a quota. Finding F8 of the same review.

  A text frame now costs what any malformed record costs: close 4000 before hello, and after it a
  record token then `err malformed` with no `q` — there is no record to take one from — on a
  connection that keeps working (B-7.1-7). No conforming client sends one. The conformance suite
  gains `text-frame-malformed`, an advisory check that a text frame is answered with a single `err`
  carrying no `q` on a connection that keeps working. Pinned by `TextFrameTest`: close 4000 before
  hello, `err malformed` then a working `sub` after it, and eight text frames drain an eight-token
  burst so the ninth is `err rate` — all three fail against the skip.

- **The two client-keyed tables are bounded.** The per-client table — the connection count and
  the new-scope bucket, keyed by address — gained an entry at every accept, before the token check,
  and kept it ten minutes after the last connection left; with IPv6 rotation or a botnet it grew at
  the connection rate, on a private Spool too, at about 250 bytes an entry. The PoW cache gained a
  `(scope, day)` entry at every verified stamp whether or not the scope was then created, so at
  the scope quota it still grew at the attacker's mining rate, unbounded by `maxScopes`. Both are
  heap, and both were slower than the fixed findings above. Finding F9 of the same review, the
  half that keying IPv6 by /64 did not cover.

  The client table holds at most 16,384 entries: an accept that finds it full sheds every entry
  with no live connection, not just the ten-minute-old ones the sweeper takes. The live entries
  number at most the connections (`SPOOL_MAX_CONNS` bounds those), so this always makes room, and
  the next 16,384 new addresses cost no scan at all. What it forgets is a drained new-scope bucket
  a client that already left would have met on its return — a client rotating through that many
  addresses already has that many buckets. The PoW cache holds at most 4,096 entries and a full
  one is not grown: the next stamp for an uncached pair is hashed again, which is all a miss ever
  costs, so the cache can hold an attacker's entries without an honest client paying more than
  one SHA-256 for it. Legitimately it holds one entry per scope created in the last two days —
  a few hundred at any default. Neither number is a variable: both are heap bounds of about
  4 MiB and 1 MiB, not policy.

  In passing, the prune is now correct under a concurrent accept. It tested an entry's connection
  count outside the map's lock and then removed by identity, and an accept landing between the
  two — the sweeper ran that race once a minute — would count its connection on an entry the
  table had dropped, with the next connection from that address on a fresh one and the
  per-address cap counting neither against the other. The accept now counts the connection in
  under the entry's own lock and the prune re-checks under the same lock. Pinned by
  `ClientTableTest` (a third address at a cap of two leaves one entry; a bucket drained by one
  address is still dry on its reconnect and refilled once the cap has shed it; an entry holding a
  live connection survives the cap and still enforces `SPOOL_MAX_CONNS_PER_IP`) and `PowGateTest`
  (at a cap of one, the second scope's stamp is hashed again after a shed and the first's is not).

- **The host Caddyfile seals `/metrics` like its siblings.** `deploy/Caddyfile` — the config for a
  Caddy the operator already runs — had no `respond /metrics 404`, while `Caddyfile.compose` and
  `nginx.conf` did and `SECURITY.md` said "both shipped proxy configs" do. The daemon token-gates
  the endpoint only on a private Spool, so a public Spool behind that file served scope counts,
  live bytes and the commons subscriber count to anyone who asked. Finding F10 of the same review.

  The line is in, with the same `read_timeout 0` transport the compose file already carried for
  idle-but-healthy subscribers, so the two Caddyfiles are the "same directives" the compose one
  claims. `SECURITY.md` now says every shipped config, since there are three. Pinned by
  `ProxyConfigTest`, which reads each config for its seal in its own syntax and fails on any
  Caddyfile or `.conf` in `deploy/` it does not know — the way a promise about "the shipped
  configs" drifts is one file at a time.

- **`SPOOL_LOG_LEVEL=TRACE` no longer writes the bearer token to the log.** The variable set the
  root level, `logback.xml` let every logger inherit it, and Ktor's websocket routing traces
  `Starting websocket session for <uri>` — a URI that on a private Spool carries `?k=<token>`. An
  operator turning the log up to chase a problem was writing the connect credential to it, on
  every connection, and `SECURITY.md` classes a token in this daemon's log as a finding. Finding
  F11 of the same review.

  `io.ktor` is pinned at `INFO` in the shipped `logback.xml`, so no root level reaches that line;
  nothing Ktor says below `INFO` is about the Spool, and the daemon's own loggers follow the root
  level as before. The README's logging section says so, and says to keep the pin in an overridden
  config. Pinned by `HelloAuthTest`, which drives the root logger to `TRACE` the way the variable
  would, connects with a token, and reads every event that reaches the root: the token appears in
  none of them, and did in Ktor's before the pin.

- **`pull` and `aget` stream their payloads one at a time instead of materializing the whole
  result.** Both handlers fetched the entire result from the store before sending the first frame:
  a `pull` up to `maxPull × maxBlob` (4 MiB at the defaults), an `aget` up to `maxAget × maxAChunk`.
  `out` suspends the moment the client stops reading, and the fetched list stayed referenced until
  the ping timeout closed the session about 90 seconds later — so sixteen connections per address
  at a few MB each, refreshed every 90 seconds, could push the daemon out of a 192–256 MiB heap
  with every configured limit respected. Measured: eight raw clients each pulling 64 × 64 KiB and
  then not reading held ~2 MB apiece. Finding F6 of the same review.

  The store now hands back the live blob ids (a `pull`) or the chunk headers (an `aget`) — 32-byte
  ids and cids, no payloads — and the handler fetches each payload with a separate `blob` /
  `attachmentChunk` call inside the send loop, right before it sends. Because the fetch sits after
  the suspending `out`, a stalled reader parks the loop holding one payload, not the whole result:
  the heap a stalled `pull` pins drops from up to 4 MiB to one blob. A payload that expired between
  the sweep and its fetch — a race only a concurrent operation on the same scope can open — comes
  back null and is dropped to `missing` (pull) or simply omitted (aget), which is the same answer
  the client would get had it never been there, and self-heals on the next digest. `AttachmentChunk`
  loses its `data` field; the SQLite store's per-blob and per-chunk lookups already existed, so this
  adds a second small indexed read per item, not a second scan.

  No wire behavior changes: the frames, their order, and the `pull` `missing` list are identical,
  and the conformance suite's `attachment-round-trip`, `attachment-get-truncated` and pull checks
  pass unchanged. Pinned by `StreamingReadTest` (a delegating store counts one `blob` per served id
  and none for a missing one, and one `attachmentChunk` per chunk in the range), by a new
  `SubPushPullTest` case (several blobs arrive in request order with the absent id alone in
  `missing`), and by the store contract tests (a chunk header carries no bytes; the payload comes
  from the per-index fetch, which is null for an absent index).

## [0.2.0](https://github.com/getknit/knit-spool/releases/tag/v0.2.0) — 2026-09-04T19:49:37Z

> The operator release. A Spool can now be reloaded, drained, credential-rotated and
> validated without dropping a connection or guessing, and it will tell you which version of
> itself is running. It also gains a commons — one optional shared scope per Spool, relayed
> but unreadable. Pre-1.0, so every interface below is still subject to change; the wire is
> additive only, with no records or error codes removed or changed, so a 0.1.0 client talks to
> a 0.2.0 Spool unchanged.

### Added

- **`SIGHUP` reloads the configuration** — quotas, rate limits and credentials change without
  restarting, so no client loses its connection to a settings change. `SPOOL_RELOAD_FILE` names a
  `KEY=value` file layered over the environment; the environment itself cannot be the source,
  because `System.getenv()` is fixed at exec and a container's variables cannot change without
  recreating it. What a reload can and cannot move, and when each takes effect, is in the README.
  Naming an unreloadable value is logged and ignored rather than fatal, and an unreadable or
  invalid file leaves the running configuration untouched.
- **`SPOOL_TOKEN_NEXT`, a second accepted credential** — rotation becomes add-new, migrate,
  promote, retire instead of a cutover that locks out every client until it updates. Both tokens
  are accepted for as long as both are set; anything that is neither is still refused. Compared in
  constant time with no early exit, so the timing does not say which credential was presented.

- **Drain mode, toggled by `SIGUSR1`** — new connections refused `503` with a `Retry-After` while
  the live ones keep being served. There was nowhere to stand between "serving" and "stopped":
  shutdown closes every session at once, so on a busy Spool an upgrade sent every client back on
  the same second. Now you drain, watch the connection count fall, and then stop.

  `SIGUSR1` rather than a second `SIGTERM`, which is what `docker stop` sends before it `SIGKILL`s
  — a two-phase TERM would drain and then be killed mid-drain by the ordinary stop path. It reuses
  the same transport refusal `SPOOL_MAX_CONNS` already uses, and for the same reason: §7.1 has no
  close code that means "come back later".

  `/healthz` deliberately keeps answering `200` — the container HEALTHCHECK, both CI pipelines and
  compose's `service_healthy` gate all probe it, and a drain that failed it would restart the
  container mid-drain. Counted by `knit_spool_drain_refused_total`, kept apart from
  `knit_spool_conns_refused_total` so a planned drain never reads as a box out of room, and shown
  as `draining=yes` on the status line.
- **`knit-spool check`**, which validates the environment, prints every resolved value, and exits
  `0` valid or `1` invalid — without binding a port, opening a store, or creating a directory.
  Confirming a configuration previously meant starting a daemon and reading its logs, which is a
  poor fit for provisioning that wants to know a config is good *before* a container starts, and
  for testing a tier template in CI. Resolved config on stdout, warnings and errors on stderr, so
  one can be parsed without filtering the other; `SPOOL_DATA_DIR` is checked for a writable parent
  and deliberately not created. It checks configuration, not store state — a commons that will not
  fit because the store already holds `SPOOL_MAX_SCOPES` scopes still fails at boot.
- **The effective configuration is logged at boot**, one `k=v` line carrying every resolved value —
  defaults included, because the value an operator misremembers is always the one they never set,
  and across a fleet that is a support call rather than a shrug. `configFromEnv` validated all of
  it and then kept the answer to itself; the only startup line reported port, PoW bits, and whether
  a token was set.

  Tokens are reported as `set`/`unset` and never printed, and the commons appears as a truncated id
  for the same reason `hello` never carries it at all — publishing it would turn a room only invite
  holders can find into one anybody who connects could subscribe to.
- **A build stamp the daemon can report about itself**, and `GET /source` to serve it: the running
  version, the commit it was cut from, and a corresponding-source URL. Nothing in the running
  process knew any of that before — the jar carried no manifest attributes, and a fleet had no way
  to answer "what is actually deployed". `knit_spool_build_info{version,commit}` is the labelled
  gauge a dashboard joins against, and one startup log line says the same thing.

  `/source` is unauthenticated on purpose. AGPL §13 obliges anyone running a modified version to
  offer its source to the users whose clients connect, so an offer behind `SPOOL_TOKEN` would not
  be one; a fork sets **`SPOOL_SOURCE_URL`** and the offer points at their repository instead of
  upstream's. Both shipped proxy configs pass it through, and both now say why. `/healthz` is
  untouched.

  Version and commit arrive as `-PspoolVersion` / `-PspoolCommit`, so neither is stored in the
  tree and a build told neither honestly reports `unknown`. `Dockerfile` takes them as build args
  — `.dockerignore` excludes `.git`, so there is no repository in the image context to ask.
- **`SPOOL_METRICS_TOKEN`, a scrape credential separate from the connect credential** (default
  unset, which keeps today's behavior: `SPOOL_TOKEN` gates `/metrics` on a private Spool). The two
  answer to different people. `/metrics` carries scope counts, live bytes and traffic shape — the
  operator's business, not the client's — and until now the only credential that opened it was the
  one every client already holds. It also ran the other way: a Prometheus scraping a fleet needed
  each Spool's *connect* secret in its scrape config.

  Setting it **replaces** `SPOOL_TOKEN` on `/metrics` rather than joining it, which is the point —
  a client holding the connect token gets `403`. That does mean a scrape configured as
  `?k=$SPOOL_TOKEN` stops working the moment the new variable is set; nothing changes until it is.
  A public Spool can set it on its own to gate metrics without becoming private.
- **A commons: one shared scope per Spool** (spec §7.4), off unless `SPOOL_COMMONS_ID` is set. It
  turns a Spool from pure infrastructure into a place — everyone on it who holds the invite can talk
  to everyone else, sealed end to end like any other scope.

  The operator mints an invite with `knit-spool commons-invite` and configures only
  `SHA-256("knit/spool/v1/commons" ‖ secret)`. The secret goes to members, so **the Spool relays a
  room it cannot read**, and this repo deliberately implements no content-key derivation at all —
  the property is structural, not a promise.

  On the data path a commons is an ordinary scope: no new record types, no new error codes. What is
  new is the policy that makes a *shared* scope survivable. Its bounds are operator-pinned, because
  the store applies whatever the most recent subscriber declared and one member asking for
  `maxFrames = 1` would otherwise evict the whole room's history. It is created at boot, so it is
  never an unknown scope and the §6.4 PoW and new-scope gates never fire for a member joining. It is
  pinned against the storage watermark, which may never shed it. And it carries a Spool-wide push
  budget (`SPOOL_COMMONS_RATE_PUSHES`, default 20/s) that the per-connection limit cannot bound —
  200 members at 10/s each is 2,000 pushes/s into one scope — which throttles *without* striking the
  connection, since congestion on a shared room is not evidence any one member misbehaved.

  `hello` advertises the room's bounds and an optional name but **never its scope id**: the id comes
  from the invite, and a Spool that published it would turn a room only invite holders can find into
  one anybody who connects could subscribe to and flood. Observability is
  `knit_spool_commons_subscribers`, `knit_spool_commons_pushes_total`,
  `knit_spool_commons_rate_limited_total`, and `commons=Nsub/Nf` in the status line — all absent
  entirely on a Spool with no commons. The conformance suite gains `commons-advertisement`,
  `commons-bounds-pinned`, and `commons-fanout`; the latter two need `--commons-invite` and skip
  without it.
- **`SPOOL_MAX_CONNS`, a total-connection cap** (default `0`, unlimited — the daemon had no global
  connection limit before this, only per-IP). At the cap the WebSocket upgrade is refused `503`
  with a `Retry-After` rather than accepted into a box that has no room for it. Deliberately not a
  close code: §7.1 defines four, none of them means "come back later", and `4003 abuse` would tell
  a client it misbehaved when it did not. A full Spool is a property of the hardware, so it is
  answered at the transport, where a multi-homing client already handles it as one more unreachable
  Spool. Counted by `knit_spool_conns_refused_total` and `refused=+N` in the status line; the
  configured ceiling is exported as `knit_spool_max_conns` and shown as `conns=N/max`.

### Fixed

- **The conformance runner's exit code `3` is documented.** `Report.summary()` has always returned
  it for a run where no MUST check failed but one or more could not be judged — the transport broke,
  or the tool itself hit a bug — and the README listed only `0`, `1` and `2`. A CI job written from
  that list treats an inconclusive run as a passing one, which is the opposite of what the code
  intends.

### Changed

- **Scope ids are truncated in the log.** The watermark's shed warning carried a full 64-character
  scope id; it now carries the first eight, and the whole id moved to `DEBUG`. A blinded Spool
  ships its lines to an aggregator that is not blinded — it retains them, indexes them, and
  outlives the scope — so a full id at `WARN` was the one identifier this daemon holds that
  survived contact with the outside world. Eight hex characters still follow one scope across a
  single log stream. The store's self-heal line already truncated, to twelve; both now go through
  one helper so there is one convention rather than two. A malformed `SPOOL_COMMONS_ID` is no
  longer echoed back in full either: one mistyped character in a real id would otherwise have put
  a near-real scope id in an `ERROR` line.
- **`deploy/docker-compose.tiny.yml` is sized against measurements** rather than caution. A 1 GB
  box holds ~2,400 concurrent clients before a container is OOM-killed — 41 KB of JVM heap and
  ~110 KB of Caddy per connection — so the overlay now targets ~2,000 of them: 4096 scopes (was
  512), 8 GiB of payload (was 256 MB), 32 KiB blobs (was 16 KiB), 4 MiB of attachments per scope
  (was 1 MiB), 256 connections per IP (was 64), 30 new scopes/min per IP (was 6), a 5-minute sweep
  interval to keep the sweeper's now-longer store-thread stall rare, and `SPOOL_MAX_CONNS=2000` so
  the ceiling is enforced rather than discovered.
- **The 1 GB overlay splits memory the other way.** Caddy, not the daemon, is what runs out first:
  at its old 128 MB ceiling it was OOM-killed at ~1,100 connections, taking every subscriber with
  it. It now gets 288 MB and a `GOMEMLIMIT`, and the daemon 352 MB with a 192 MB heap.
- **`HOSTING.md` documents what the tier actually holds**, with the per-connection, sweeper, store
  thread, transfer, and disk figures behind the numbers above.

## [0.1.0](https://github.com/getknit/knit-spool/releases/tag/v0.1.0) — 2026-08-18T19:29:49Z

> First implementation of the v1 Spool protocol, and the first tagged release. Pre-1.0 every
> interface below is subject to change, and only the wire protocol's own compatibility rules, which
> are versioned separately from this daemon, are stable.

### Added

- **Record layer** — CBOR `hello`/`sub`/`digest`/`list`/`pull`/`blob`/`push`/`event`/`ok`/`err`,
  pinned byte-for-byte to the spec's §13 vectors by `SpecVectorTest`, with forward-compatible
  tolerance of unknown records and fields.
- **Handshake** — version negotiation, advertised limits, and bearer-token private Spools
  (`wss://host/spool/v1?k=…`).
- **Fan-out** — live `event` delivery to every other subscriber of a scope, `q`-correlated replies,
  and idempotent duplicate pushes.
- **Retention** — oldest-by-arrival eviction, count-bounded tombstones, and per-scope digests with
  unsolicited re-anchors after eviction or expiry.
- **Attachments** (§6.5/§7.3) — `ahave`/`ahas`/`aget`/`achunk`/`aput`, chunk presence bitmaps,
  first-write-wins with `conflict` on mismatch, truncated (never refused) over-long `aget`, and a
  per-scope byte quota. `SPOOL_MAX_ATTACH_BYTES=0` removes the whole family from `hello`.
- **Abuse control** — stateless PoW on SUB and on the shed-scope PUSH-recreate path, with the
  per-`(scope, day)` cache; per-connection and per-IP rate limits (`rate` + `retryMs`, escalating to
  close 4003); and a global storage watermark that sheds the least-active scope.
- **Persistence** — SQLite (WAL, self-healing boot recompute) or in-memory behind one store
  contract, plus a periodic sweeper.
- **Ops** — `GET /healthz`, `GET /metrics` (Prometheus text, token-gated on private Spools),
  graceful shutdown, and a periodic one-line status log under its own `app.getknit.spool.Status`
  logger — gauges absolute, everything else a delta since the previous line
  (`SPOOL_STATUS_MS`, 5 min; `0` disables).
- **`knit_spool_egress_bytes_total`** — fan-out means one push leaves as (subscribers − 1) copies,
  and on a metered link the transfer allowance binds long before CPU or memory does.
- **Conformance suite** (`:conformance`) — a CLI that validates *any* live Spool over WebSocket, TAP
  on stdout and a MUST tally on stderr. Depends only on `:protocol`, never on `:daemon`, so it tests
  the wire contract rather than this repo's internals. `--destructive` enables the quota and
  rate-limit checks; `--token-file` keeps a bearer token out of argv, where `ps` and shell history
  can read it.
- **Deployment** — a container image (JRE-only runtime stage, uid 65532, `/data` volume, `/healthz`
  HEALTHCHECK); Caddy and nginx reverse-proxy configurations, both keeping the `?k=` token out of
  access logs; a self-contained TLS compose stack that issues and renews certificates; and a *tiny*
  overlay for 1 GB boxes that side-loads or pulls the image instead of building it, caps every
  container, bounds the log driver, and re-sizes the limits for a metered link.
- **CI** — two pipelines over the same gating checks. GitHub Actions
  ([`.github/workflows/ci.yml`](https://github.com/getknit/knit-spool/blob/main/.github/workflows/ci.yml))
  runs `check` with merged coverage, `koverVerify`, and the conformance suite against the freshly
  built daemon on every pull request, and publishes the coverage badge on a default-branch push. The
  maintainer's internal GitLab pipeline
  ([`.gitlab-ci.yml`](https://github.com/getknit/knit-spool/blob/main/.gitlab-ci.yml)) runs the same
  two test jobs and adds what needs a registry credential: a kaniko image build, advisory Trivy
  filesystem/image and markdownlint scans, and a tag-only release job.
- **Releases** — a `v*` tag runs
  [`.github/workflows/release.yml`](https://github.com/getknit/knit-spool/blob/main/.github/workflows/release.yml),
  which is the default source of release images. It re-runs `check` and the conformance suite
  against the tagged tree, then publishes a multi-arch (`linux/amd64`, `linux/arm64`) image to GHCR
  and Docker Hub with a signed build provenance attestation, and opens a draft GitHub Release
  carrying the distribution archives and their `SHA256SUMS`. The image is built from
  [`Dockerfile.dist`](https://github.com/getknit/knit-spool/blob/main/Dockerfile.dist), which layers
  a natively compiled distribution onto the multi-arch JRE base instead of compiling under emulation.
- **Community and automation** — GitHub issue forms, a pull-request template, label-driven canned
  replies, keyword triage, and stale sweeps under
  [`.github/`](https://github.com/getknit/knit-spool/tree/main/.github).
- **Coverage reporting** (Kover) — one merged report over all three modules
  (`./gradlew koverHtmlReport`), plus per-module reports. `koverVerify` holds line and branch floors
  as a ratchet against tests being deleted, and the merged percentage is published as the README's
  coverage badge. Process entry points and generated serializers are excluded — the former only run
  out of process, under the conformance self-test, where Kover cannot see them.

### Changed

- Hot-path hex encoding, digest computation, and store queries reworked to cut per-record overhead.

### Fixed

- The WebSocket close path no longer surfaces a ping-timeout `IOException` as an error.
- The conformance runner reports non-assertion failures diagnosably, and tallies transport faults
  apart from spec violations — a Spool that drops the connection no longer looks like a Spool that
  answered wrongly.
- The container build no longer races the Kotlin compile daemon's `/tmp` lock file under kaniko
  (compilation runs in-process), and `mkdir -p /data` tolerates kaniko creating the `VOLUME` path
  during stage setup.

## About this file

**Wire compatibility is versioned separately from this daemon.** The Spool protocol's own version is
negotiated in the handshake and specified in
[`docs/SPOOL_PROTOCOL.md`](https://github.com/getknit/knit/blob/main/docs/SPOOL_PROTOCOL.md); a major
version of this daemon does not imply a new protocol version, and a protocol change never arrives
here first. Entries that move the wire, the on-disk store, or a configuration default are called out
as such — those are the ones operators have to read.

This changelog follows the provisional changelog standard drafted at
[whatsnew.fyi](https://whatsnew.fyi/spec) — YAML frontmatter, one `##` heading per release newest
first, and [Keep a Changelog](https://keepachangelog.com)'s six categories, with versions following
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). This heading and `## Unreleased` carry no
date, so neither is a release-heading candidate and consumers skip both.
