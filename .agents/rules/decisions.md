# Decisions

When an ADR must be read, and how a new one is recorded. Routed from
[`AGENTS.md`](../../AGENTS.md): match the trigger table here before touching code,
and read the whole file before recording an architectural or product-scope choice.

## When to read one

Every row names a **trigger** and a **file**. Follow the rows that match the task and
skip the rest. The traps live in the routed files, not here: if a trigger row starts
growing an explanation, that explanation belongs in the ADR.

| If touching | READ |
| --- | --- |
| `ent`, entitlement tickets, `turnreq` gating or `hello.stun` | [ADR 2026-10.bxsg](../memory/decisions/2026-10-bxsg-entitlement-tickets-gate-turn.md) |
| `TURN_*` quotas, `bps-capacity` or the relay port range | [ADR 2026-10.y2ph](../memory/decisions/2026-10-y2ph-the-turn-overlay-s-default.md) |
| `maxScopes`, scope deletion, `reclaimIdle` or `shedOldestScope` | [ADR 2026-10.d2zb](../memory/decisions/2026-10-d2zb-bare-scopes-are-reclaimed.md) |
| `auto_vacuum`, `incremental_vacuum`, `reclaimSpace`, `temp_store_directory` or the store file's size | [ADR 2026-10.us34](../memory/decisions/2026-10-us34-freed-sqlite-pages-go-back.md) |
| the scope quota's count (`scopeRows`, `scopeDelta`), `idx_scopes_empty`, `BARE_BY_ACTIVITY_SQL`, or a new statement that inserts into or deletes from `scopes` | [ADR 2026-10.ywkw](../memory/decisions/2026-10-ywkw-a-new-scope-is-admitted.md) |
| `ScopeStore.sweep`, `ScopeStore.reclaimIdle`, `ScopeBatch`, `inBatches`, `SWEEP_BATCH_SCOPES`, `SWEEP_WINDOW_SQL`, `RECLAIM_WINDOW_SQL` or any pass over every scope on the store thread | [ADR 2026-10.d9ez](../memory/decisions/2026-10-d9ez-the-sweep-runs-in-batches.md) |
| `cast`, `handleCast` / `fanOutCast`, `SPOOL_*CAST*` or `Tickets.FL_CAST` | [ADR 2026-10.3wdy](../memory/decisions/2026-10-3wdy-casts-fan-out-unstored.md) |
| `sig`, `handleSig` / `sigRefusal`, `fanOutLive`, `SigDrop`, `SPOOL_*SIG*`, or adding a gate to a live lane | [ADR 2026-10.2q49](../memory/decisions/2026-10-2q49-a-signal-lane.md) |
| `SPOOL_MAX_SCOPE_SUBSCRIBERS`, a cap or count in `handleSub`, a `quota` answer to a `sub`, or any bound on fan-out or egress per scope | [ADR 2026-10.fxcs](../memory/decisions/2026-10-fxcs-live-subscribers-per-scope-are.md) |
| `aput` gating, `Tickets.FL_FILES`, `SPOOL_TICKET_GATES` or `entGates` | [ADR 2026-10.h6pt](../memory/decisions/2026-10-h6pt-tickets-gate-verbs-per-connection.md) |
| a ticket's `am`, `Tickets.Reason.SIZE` or `ticket-mint --am` | [ADR 2026-10.h4ps](../memory/decisions/2026-10-h4ps-a-ticket-s-am-claim.md) |
| a ticket's `aud`, `SPOOL_TICKET_AUDIENCE_ALIAS`, `TicketConfig.audiences` or renaming a ticketed spool | [ADR 2026-10.zprp](../memory/decisions/2026-10-zprp-a-renamed-spool-accepts-tickets.md) |
| scope creation on a ticketed spool, `create` in `SPOOL_TICKET_GATES`, `SPOOL_TICKET_KEY_NEXT` or per-pseudonym rate limits | [ADR 2026-10.x9gq](../memory/decisions/2026-10-x9gq-scope-creation-stays-open.md) |
| `KNOWN_VARS`, `bootOnly()` / `reloadable()`, a config default, the version literal or `EnvContractTest` | [ADR 2026-10.8ymn](../memory/decisions/2026-10-8ymn-main-builds-carry-a-numbered.md) |
| commons rooms: `SPOOL_COMMONS_*` or `SPOOL_COMMONS_<n>_*`, `roomsFromEnv`, `hello`'s `rooms` or `commons`, `commonsBudget`, `commons-invite` | [ADR 2026-10.5cwn](../memory/decisions/2026-10-5cwn-one-spool-runs-up-to.md) |
| reloading rooms: `RoomTable`, `roomTable`, `reloadRooms`, `Conn.rooms`, `toldOtherwise`, `closeForNewHello`, `roomLock`, or `configFromEnv`'s `roomLimits` | [ADR 2026-10.hs75](../memory/decisions/2026-10-hs75-commons-rooms-reload-on-sighup.md) |
| `SPOOL_RELOAD_FILE`, `readEnvFile`, `bootEnvironment`, or anything boot or `check` reads from the environment | [ADR 2026-10.hnqs](../memory/decisions/2026-10-hnqs-boot-layers-spool-reload-file.md) |
| several TURN servers: `SPOOL_TURN_<n>_*`, `turnFromEnv`, `TurnConfig.select`, `TurnUris`, `hello`'s `turnHosts`, `turnreq`'s `host`, or `knit_spool_turn_issued_total`'s `server` label | [ADR 2026-10.u5f4](../memory/decisions/2026-10-u5f4-a-spool-signs-for-up.md) |
| the conformance runner's HTTP engine, `conformanceHttpClient`, a `ktor-client-*` dependency in `:conformance`, or how `SpoolClient` classifies a dead connection | [ADR 2026-10.3kgr](../memory/decisions/2026-10-3kgr-the-conformance-runner-speaks-websocket.md) |
| public wording about money, supporters or ticket holders: the README's Support section, "hobby", or prose that says who pays for TURN or files | [ADR 2026-10.zm4z](../memory/decisions/2026-10-zm4z-public-copy-names-supporters.md) |
| `graalvmNative`, `nativeCompile`, `nativeDistTar`, `-march`, `META-INF/native-image`, `scripts/native*`, the serialization plugin outside `:protocol`, `--install-exit-handlers` or `BuildInfo.runtime` | [ADR 2026-11.bxce](../memory/decisions/2026-11-bxce-a-native-aarch64-musl-binary.md) |
| a proxy's TLS groups: `ssl_ecdh_curve`, a Caddy `curves` list, a new proxy config in `deploy/`, or the TLS of coturn's `turns:` | [ADR 2026-12.6tee](../memory/decisions/2026-12-6tee-shipped-proxies-offer-hybrid-post.md) |
| `deploy/openwrt/`, `knit-spool.init`, `USERID`, an `.apk` or `.ipk`, `SPOOL_BIND`, or nginx on the router | [ADR 2026-11.zmc3](../memory/decisions/2026-11-zmc3-openwrt-gets-a-procd-service.md) |

## Where they live

One file per decision under [`../memory/decisions/`](../memory/decisions/). The index
at [`../memory/decisions.md`](../memory/decisions.md) is a **generated router** over
them.

## Adding one

**Record every decision through the `adr` skill** (`/adr` in Claude Code). It knows
this convention, the lint rules an ADR body must pass, and the supersede procedure.
An agent without that skill runs the same script directly:

```sh
python3 scripts/adr.py new "<title>" --topics a,b   # scaffolds the file, prints the citation
# write the body
python3 scripts/adr.py index                        # regenerates the router
python3 scripts/adr.py lint                         # markdownlint via lintorama
```

**Never hand-edit the router.** `python3 scripts/adr.py index --check` fails instead
of writing, and CI runs it.

`new` deliberately does *not* update the router: a decision appears there once it is
written, not while it is a stub.

Once the body is written, add a row under [When to read one](#when-to-read-one) if the
next task in that area would need the decision. A decision nobody is routed to is a
decision nobody reads.

## Ids are minted, not chosen

A new ADR is `YYYY-MM.suffix` with a random four-character suffix (`ADR 2026-08.k3f9`),
because a sequence number is itself the merge conflict: every branch reads the same
"next number" and takes it. Sequence ids that predate the convention stay valid.

**Cite whichever form an ADR carries, and never renumber one.** The generator refuses a
duplicate id, a missing frontmatter key, a filename that disagrees with its `id` and
`slug`, and a `# ADR …` heading that disagrees with its frontmatter. That last check is
load-bearing: every citation in the codebase resolves by grepping for that heading.

## What belongs in one

An ADR records a decision **and what it cost**. The scaffold's three labels are the
shape:

- **Context**: what was observed, and what it was mistaken for. Numbers where there
  are numbers.
- **Decision**: what changed, and what the alternative was.
- **Consequences / limits**: what this costs, what it does not cover, and the trap
  the next person will reach for. **Name the test or check that keeps it true.**

That last line earns its keep. A decision with no named guard is a decision the next
refactor undoes without noticing.

To reverse a decision, write a new ADR and change the old one's `Status:` line to
`Superseded by ADR <id> (<date>)`. Never delete an ADR: its id is cited in commit
messages that cannot be rewritten.

## Every count in an ADR is point-in-time

An ADR records what was measured **on the day it was written**. A count inside
`memory/decisions/` is evidence for that decision and **never a statement of what is
true now**. Do not quote one as the current figure, and do not carry one into a new
comment, doc or answer. Measure again instead.

## Consult before deciding

Read the router at [`../memory/decisions.md`](../memory/decisions.md) for prior choices
before making an architectural or product-scope call. The ADR is usually faster than
the argument, and a re-litigated decision should end in a new ADR that supersedes the
old one, not in a silent reversal.
