# Hosting a Spool

Where to run one. This is the host-shopping half: what a Spool needs from a box, what your bill
actually depends on, and which providers fit. The commands are in [`README.md`](README.md#-deploy).

A Spool is a small favour you do for a handful of people. It holds sealed frames it can't read, for
scope ids it can't map to anyone, and forgets them on a timer. Clients multi-home across several
Spools and union what comes back, so nothing is riding on yours in particular: if it dies, any
member who still has the frames re-pushes them somewhere else. Buy accordingly. The cheapest tier
that stays up is usually the right one, and if you want redundancy the answer is a second Spool
somewhere else, not a bigger box.

If you'd rather not shop at all, [Knit Hosted](https://hosted.getknit.app) runs this same daemon
for you: a public release, pinned by digest, on Hetzner in the EU, at its own hostname under
`spool.getknit.app` with the certificate renewed for you and a token you rotate from a dashboard
without dropping a device. Plans are priced by how many devices can connect at once, paid a month
at a time. What it keeps about you is an email address, a billing reference and an instance id —
the [README](README.md#-deploy) has the rest.

## Contents

- [What a Spool needs from a host](#what-a-spool-needs-from-a-host)
- [What a 1 GB box actually holds](#what-a-1-gb-box-actually-holds)
- [What your bill depends on](#what-your-bill-depends-on)
- [Providers](#providers)
- [Linode, where the canonical instance runs](#linode-where-the-canonical-instance-runs)
- [Poor fits](#poor-fits)
- [Home and self-hosted](#home-and-self-hosted)
- [OpenWrt One, an appliance](#openwrt-one-an-appliance)
- [Post-quantum TLS](#post-quantum-tls)
- [Architecture](#architecture)
- [What a commons costs](#what-a-commons-costs)
- [What TURN costs](#what-turn-costs)
- [Several TURN boxes](#several-turn-boxes)
- [What casts cost](#what-casts-cost)
- [What signals cost](#what-signals-cost)
- [What ticketed uploads hold](#what-ticketed-uploads-hold)
- [Upgrading without a reconnect storm](#upgrading-without-a-reconnect-storm)
- [Before you commit](#before-you-commit)
- [If you modify it](#if-you-modify-it)

## What a Spool needs from a host

| Need | Figure | Why |
|---|---|---|
| RAM | 1 GB | The JVM is pinned to `-Xmx256m`; ~450 MB RSS once metaspace, threads, and CIO's direct buffers are counted. A 512 MB box leaves no headroom for a spike, and on a box that size the OOM killer's next pick is often sshd. |
| CPU | 1 shared vCPU | The store runs on one thread and sustains order-1000 pushes/s on a $5 tier. TLS and PoW verification are the only other work. CPU won't be your constraint. |
| Disk | 10–25 GB | Payload is bounded by `SPOOL_MAX_BYTES` (256 MB default) and the image is ~150 MB. The rest is logs, so cap them. |
| Transfer | 1 TB/month, minimum | The one to shop on. See below. |
| Network | Public IPv4, a DNS name, inbound :80 and :443 | ACME needs :80 to issue, clients need :443. IPv6 is good to have but not enough on its own; plenty of mobile networks still want the A record. With the experimental TURN overlay, also 3478/udp, 5349/tcp and the relay range (49160–49999/udp); 3478/tcp only if you add a `turn:…?transport=tcp` URL to `SPOOL_TURN_URLS` (S-7.6-25). |
| Uptime | Whatever the tier gives you | Clients treat a missing Spool as a missing Spool. Don't buy an SLA for this. |

Anything sold as a 1 GB VPS for $4–6/month clears that. So does a spare machine at home, with the
caveats [below](#home-and-self-hosted).

## What a 1 GB box actually holds

**About 2,400 concurrent clients, and the thing that runs out is memory in the reverse proxy.**
These are measurements off a JVM pinned to one core with `-XX:ActiveProcessorCount=1` and a real
`caddy:2-alpine` terminating TLS in front, scaled to the tier by the ~1.8× single-core gap between
the test machine and a Nanode:

| Per client | Cost | Notes |
|---|---|---|
| Daemon | 41 KB of JVM heap | An idle WebSocket: two Ktor CIO byte channels, the frame channels, and the `Conn` bookkeeping. Off-heap is noise — NMT puts direct buffers under 1 MB in total. |
| Caddy | ~110 KB while connections are arriving, ~41 KB settled | Two 32 KB copy buffers plus TLS state per proxied socket, and Go lets the burst's garbage pile on top unless `GOMEMLIMIT` says otherwise. |

Everything else has an order of magnitude in hand at that number:

| Resource | Measured | Where 2,000 clients land |
|---|---|---|
| Store thread | ~4,000 pushes/s | 2,000 clients at a message a minute is 33/s |
| Sweeper | ~26 µs per scope, on the store thread | 4096 scopes is a ~110 ms stall every 5 min |
| Transfer | 1 TB/month = 386 KB/s | ~14 GB/month of sealed text; ~230 GB even at 16 KiB a frame |
| Disk | ~1.2× payload, ~160 B per scope row, plus up to 4 MiB free | 8 GiB of payload is ~10 GB of the 18 GB free |
| Space reclaim | ~20 ms per 8 MiB handed back, on the store thread | Up to 512 MiB per sweep, in 8 MiB batches that let records through between them |

Two failure modes are worth knowing before you meet them. Caddy at the old 128 MB ceiling was
OOM-killed at ~1,100 connections, and `restart: unless-stopped` then walks every client back into
the same wall. And the daemon does not OOM when its heap fills — it full-GCs every 700 ms for 190 ms
at a time, which looks like a network problem and is not one. Both are why
[`deploy/docker-compose.tiny.yml`](deploy/docker-compose.tiny.yml) splits the box's ~640 MB of
container budget 352/288 and targets ~2,000 rather than the ~2,400 the hardware will technically do.

The disk row is what the file holds *now*. SQLite reuses freed pages but never shrinks its file on
its own, so the sweeper hands free space back once more than 4 MiB has built up (ADR 2026-10.us34).
After a burst expires or the watermark sheds, the file follows within one sweep, 5 minutes by
default. The disk must still hold the peak: size it for `SPOOL_MAX_BYTES`, not for a quiet day.
`knit_spool_store_file_bytes` reports the file and its write-ahead log, next to
`knit_spool_live_bytes`, so you can see the gap between the two.

Neither failure announces itself, which is what `SPOOL_MAX_CONNS` is for. Set it and the Spool
stops accepting at the number you chose: the WebSocket upgrade is refused `503` with a
`Retry-After` instead of becoming the connection that tips the box over. That is a limit on the
box, not in the protocol — §7.1 has four close codes and none of them means "later" — so it lands
at the transport, where a client that multi-homes already knows what to do with it. `refused=+N` in
the status line and `knit_spool_conns_refused_total` are how you find out it is happening; the
overlay sets it to 2000.

Reach for a second Spool before a bigger box. Two $5 boxes in different regions are worth more to
the people using them than one box with twice the RAM, because the failure they protect against is
the box being gone, not the box being full.

## What your bill depends on

Egress. Every push fans out to (subscribers − 1) copies, so what leaves the box is a multiple of
what arrives, and the multiplier is the size of the conversation. Metered transfer binds long before
CPU does, and — once attachments are in play — before memory does too.

`SPOOL_MAX_SCOPE_SUBSCRIBERS` (64 by default) caps that multiplier for every conversation but a
commons room, which [What a commons costs](#what-a-commons-costs) sizes on its own. Anyone who
learns a scope id can subscribe to it (spec §10.4), so without the cap one client opening many
connections could make each message, cast or sig into that scope leave thousands of times. A Knit
group is at most eight members, so 64 leaves room for every member's devices. Lower it only if you
know your groups are smaller; `knit_spool_subs_crowded_total` counts the subscriptions it refused.

The arithmetic is easy: 1 TB/month is about 386 KB/s sustained outbound. That's an enormous number
of sealed text frames and a very ordinary number of attachments, which is why the blob and
attachment ceilings — not the box — are the knobs that set the bill.

Compare providers on three things, in this order:

1. Included transfer. 1 TB is the common floor; some hosts include 20 TB at the same price.
2. The overage rate, which is where a cheap tier gets expensive.
3. What happens when you hit the cap: billed overage, throttling, or a suspended instance. Worth
   knowing which one before it happens.

> [!TIP]
> Watch `knit_spool_egress_bytes_total` in `/metrics` from the first week. It counts CBOR record
> payload and excludes WebSocket and TLS framing, so it reads a few percent under what your provider
> bills — close enough to spot a trend before the invoice does.

## Providers

All of these run the container fine. Prices and allowances are what they were in August 2026 and
providers change them without asking, so treat the table as a shortlist to check rather than a
quote.

| Provider | Entry tier | Transfer | Notes |
|---|---|---|---|
| [Linode (Akamai)](https://www.linode.com/lp/refer/?r=9ff78b194fe5bdf1caebb29664229d5cdbe821af) | Nanode 1 GB, ~$5/mo | 1 TB | Where the canonical Spool runs; see [below](#linode-where-the-canonical-instance-runs). |
| Hetzner Cloud | CX22, ~€4/mo | 20 TB | Far more transfer per euro than anything else here, and 4 GB of RAM at the entry price. EU and US locations; the US regions bill IPv4 separately. |
| DigitalOcean | 1 GB droplet, ~$6/mo | 1 TB | Good docs, no surprises. The $4 512 MB tier is under spec, so skip it. |
| Vultr | 1 GB, ~$5/mo | 1–2 TB | The widest region list of the group, including places the others don't sell. |
| OVHcloud / Scaleway | ~€4/mo | Unmetered or generous | Cheap EU capacity. Unmetered here means a bandwidth ceiling rather than a byte cap, which suits this workload. |
| Oracle Cloud Free Tier | Ampere ARM, free | 10 TB | Free, and the allowance is real. ARM capacity is frequently unavailable to new accounts, idle instances can be reclaimed, and signup verification fails for a lot of people. Worth trying, not worth planning around. See [Architecture](#architecture) for the ARM caveat. |

All of them work. If you'd rather have it decided for you: Hetzner for the most headroom per euro,
Linode if you want to run what the reference deployment runs.

Region matters more than which company you pick. A Spool exists to be reachable when two phones
can't reach each other directly, so put it somewhere with a decent path to the people using it — and
if the group already has one Spool, put yours on a different provider or in a different region.
Overlap without agreement is the whole redundancy story.

## Linode, where the canonical instance runs

The reference Spool, `wss://lax.spool.getknit.app/spool/v1`, is a $5 Linode Nanode (1 GB, 1 TB
transfer) in `us-lax`, behind Caddy with an automatic Let's Encrypt certificate. Every sizing figure
above came off that box, as did
[`deploy/docker-compose.tiny.yml`](deploy/docker-compose.tiny.yml), which exists because the box has
1 GB of RAM and nothing else to spend it on.

If you're signing up for Linode anyway, this project has a referral link:

<https://www.linode.com/lp/refer/?r=9ff78b194fe5bdf1caebb29664229d5cdbe821af>

New accounts get $100 in credit through it, and once an account has been active for a while the same
program credits the one that pays for the canonical Spool's hosting. Both halves are Linode's
program rather than something this project negotiated, and the amounts and time windows are theirs
to change, so the linked page is the authority on the current terms.

Using it costs you nothing over the normal price and it covers a $5/month box that anyone can point
a client at. Nothing in Knit Spool works better on Linode, though, and a Spool you run somewhere
else is worth more to this project than a referral is.

## Poor fits

Not everything that runs containers runs a Spool. The protocol wants one long-lived WebSocket per
client, held open for hours, plus a durable disk. That rules out a fair amount of the modern hosting
market:

- Serverless and edge functions (Lambda, Cloud Run's request model, Workers, Vercel Functions). No
  long-lived inbound WebSocket, no local disk that survives the request, and per-request billing
  against connections measured in hours.
- Scale-to-zero PaaS. Suspending an idle instance drops every subscriber's connection, and on the
  platforms that also discard the filesystem it takes the SQLite database with it. If your host has
  a scale-to-zero setting, turn it off.
- Free tiers that sleep, for the same reason.
- Container hosts with ephemeral disk. `SPOOL_DATA_DIR` wants a real volume. Without one the daemon
  still runs — in memory — but every restart drops every frame, which is legal per the spec and
  annoying in practice.
- Cloudflare's proxy in front of it. The orange cloud terminates WebSockets on its own idle timeouts
  and isn't what the shipped proxy configs expect. Cloudflare DNS is fine; Cloudflare proxying is a
  support burden you don't need. Tunnels carry the same caveat, plus WebSocket-proxy terms worth
  reading first.

## Home and self-hosted

A spare mini PC, an old laptop, or a NAS running Docker will do this happily; a 1 GB VM's worth of
resources isn't hard to find at home. What you take on:

- Residential ISP terms often forbid inbound servers, and CGNAT means no inbound at all on a lot of
  connections. Check both before planning around it.
- A dynamic IP needs dynamic DNS, and clients holding the old address reconnect the slow way.
- Uptime is yours: power cuts, the reboot you forgot, the router firmware update. That's survivable,
  since clients treat a missing Spool as a missing Spool, but be straight about it with whoever else
  is relying on the box.
- Exposing :443 from your home network deserves some thought. The daemon serves plain WebSocket and
  expects TLS at a reverse proxy, so put the proxy on the box rather than forwarding the port
  straight through.

Worth weighing first: the usual reason to self-host is keeping your data off someone else's disk,
and a Spool doesn't hold your data. It holds ciphertext it can't open, for scope ids it can't map to
anyone, and drops it on a timer. The design already assumes the Spool is untrusted, so hosting it
yourself buys less privacy here than it would for nearly anything else you'd run at home.

## OpenWrt One, an appliance

A router can be the box. The OpenWrt One (MediaTek MT7981B, two Cortex-A53 cores, 1 GB of RAM, an
M.2 slot) runs the native build of the daemon (ADR 2026-11.bxce), one aarch64 binary that needs no
JVM, as a procd service from the OpenWrt package each stable release attaches (ADR 2026-11.zmc3).
What changes against the sizing above: the binary runs under a 128 MB heap cap by default (`heap_mb`
in `/etc/config/knit-spool`), and its resident memory is a fraction of the JVM's. Measured on an
OpenWrt One running 25.12.5 on 2026-11-08, package installed with `apk add`, service started by procd,
no load beyond the conformance suite:

| Figure | Measured |
| --- | --- |
| Installed | 44 MB under `/usr/lib/knit-spool`, about 20 MB of the overlay once UBIFS has compressed it |
| Resident, idle | 35 MB with the in-memory store; 39 MB with a SQLite store and tickets, TURN and a commons room on |
| Resident after the conformance suite | 46 MB in memory; 59 MB with the SQLite store and every feature on |
| Cold start to a healthy `/healthz` | 0.2 s through procd; `service knit-spool restart` is answering again in 0.25 s |
| Stop | SIGTERM to exit in under 0.1 s with no session open, the SQLite WAL checkpointed and gone |
| Conformance | 60 of 60 against the loopback listener, from a LAN host over an SSH tunnel |

The archive alone also runs, unpacked under `/tmp`, for a look before installing anything.

What it looks like, end to end:

1. **A disk for the store, or none.** SQLite's write-ahead log churns on every push, which is the
   wrong workload for the router's SPI NAND. Mount the M.2 drive or a USB disk (`block-mount`,
   `/etc/config/fstab`) and point `data_dir` at it. Leave `data_dir` empty and the store is the
   heap: nothing wears, and every frame is forgotten on a restart, which the design tolerates (a
   missing Spool is a missing Spool) but the people relying on it may not expect. The init script
   warns in `logread` when `data_dir` sits on the flash overlay.
2. **Install and configure.** `apk add --allow-untrusted ./knit-spool-<version>-r1.apk` on OpenWrt
   25.12 (`opkg install` the `.ipk` on 24.10). Put a token and anything else from the README's
   configuration table in `/etc/knit-spool/env`; the box side (`port`, `bind`, `data_dir`,
   `heap_mb`) is UCI. `service knit-spool check` prints what boot will resolve.
3. **TLS on the router.** The daemon binds `127.0.0.1` and speaks plain WebSocket. `nginx-ssl` with
   a certificate from the `acme` package terminates TLS, using the server block the package installs
   as `/etc/nginx/conf.d/knit-spool.conf.example`; `ddns-scripts` keeps the name pointed at a
   dynamic address. Open 443 from `wan` in the firewall, never 9470.
4. **Run.** `service knit-spool enable && service knit-spool start`, then `logread -e knit-spool`
   for the startup line, which says `native`. `service knit-spool reload` re-reads the env file
   without dropping a connection; a UCI change is a `restart`, and the reconnect-storm section
   below applies to it as to any restart.

Two things to know. Lines in `logread` carry two timestamps, logback's and logd's. And the service's
stop budget (`term_timeout 15`) is sized for a home spool's handful of connections; a router holding
hundreds needs it raised along with `SPOOL_MAX_CONNS`.

## Post-quantum TLS

Anyone who records a Spool's traffic today can keep the recording until a quantum computer can
break its key exchange. Message content is sealed end to end and stays out of reach. A classical
TLS recording would still give up the bearer token in `?k=`, any entitlement ticket, and every scope
id each client pushed to or subscribed to, which says which conversations met on this Spool and
when. The hybrid group `X25519MLKEM768` closes that. It runs X25519 and ML-KEM-768 together, so it
is no weaker than X25519 even if ML-KEM falls. A client that does not offer it gets X25519, so
nothing breaks.

The daemon speaks plain WebSocket and leaves TLS to the proxy (its JDK 21 cannot offer the group),
so this is a proxy setting (ADR 2026-12.6tee):

- **Caddy** 2.10 and later offers it by default. The compose overlays' `caddy:2-alpine` was 2.11
  on 2026-12-04.
- **nginx.** Both shipped server blocks set
  `ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1`, which needs nginx built with
  OpenSSL 3.5 or later (`nginx -V`). On an older OpenSSL, such as Debian 12's 3.0, nginx refuses
  the line and does not start. That is deliberate: the alternative is a proxy that quietly serves
  classical TLS. Run nginx on a newer OpenSSL (Debian 13, or the
  `nginx:stable` image), switch to the Caddy config, or delete the line knowing what it costs.
  OpenWrt 25.12's `libopenssl3` is 3.5.
- **coturn.** The TURN overlay's pinned `coturn/coturn:4.18.0-alpine` carries OpenSSL 3.5, so
  `turns:` on 5349 offers the group with no setting.

Check from any machine with OpenSSL 3.5 or later:

```sh
openssl s_client -connect spool.example.com:443 -groups X25519MLKEM768 -brief </dev/null 2>&1 | grep group
```

It should print `Negotiated TLS1.3 group: X25519MLKEM768`. A handshake failure means the proxy
offers only classical groups. Repeat it on `:5349` if you run TURN.

## Architecture

Published images are multi-arch — `linux/amd64` and `linux/arm64` — so Oracle's Ampere, Graviton,
and a 64-bit Raspberry Pi pull and run without building anything. Knit Spool is pure JVM, so both
architectures carry the same bytecode over the matching `eclipse-temurin` JRE base.

If you build from source instead, the Gradle build stage wants more memory than a 1 GB box has:
build on a machine with room and move the result over. The README covers how.

The native binary is the exception to "pure JVM": `knit-spool-<version>-linux-aarch64-musl.tar.gz`
on each release is a GraalVM native image of the same daemon, built on musl, so it runs on OpenWrt
and Alpine on 64-bit Arm with no JVM at all (ADR 2026-11.bxce). It is built only on arm64 hosts;
`scripts/native/build.sh` is the whole recipe, and `scripts/native-acceptance.sh` is what every
pull request proves it against.

## What a commons costs

A commons (`SPOOL_COMMONS_ID`, see the README) changes a Spool's load shape more than any other
single setting, because a room is one scope all its members are subscribed to at once.

Fan-out is the whole story. An ordinary conversation scope has two to eight subscribers, so a push
leaves as a handful of copies. A commons with *N* members sends *N − 1*. At 500 members that is 499
copies of every message: a 4 KB frame pushed once leaves as ~2 MB. Egress is what a metered link
bills for, so size the room against your transfer allowance and not against your RAM —
`knit_spool_egress_bytes_total` is the counter that tells you where you actually are.

That is what `SPOOL_COMMONS_RATE_PUSHES` is sizing. It is the room's *total* budget, not a
per-client one, precisely because the per-connection limit multiplies by however many people showed
up. The default 20/s against 500 members is roughly 10,000 outbound frames/s at peak — fine for a
box that can already hold 500 connections, and the knob to lower if your link cannot. Raising it
raises peak egress by the same multiple.

Several rooms add up: peak egress is each room's rate times its members, summed.
`SPOOL_COMMONS_RATE_TOTAL` caps the pushes of every room together (default 40/s, or the largest
room's own rate if higher), however many rooms are busy at once. Size it against the link, and each
room's `SPOOL_COMMONS_RATE_PUSHES` against how busy that room should be allowed to get.

The two costs a commons does *not* add: each room holds one scope's worth of bytes
(`SPOOL_COMMONS_MAX_FRAMES × SPOOL_COMMONS_MAX_BLOB`, every room's together checked against
`SPOOL_MAX_BYTES` at startup, since none of them can be shed),
and the fan-out itself is non-blocking sends on the pushing connection's coroutine — microseconds,
not a stall. A member who never drains is disconnected as a slow consumer rather than being allowed
to back everyone else up.

## What TURN costs

The experimental TURN overlay (`docker-compose.turn.yml`, see the README) relays the voice calls
that cannot connect peer to peer, which is the minority but not a rare one: carrier-grade NAT on
mobile networks pushes it to somewhere around 10–20%.

Bandwidth is the cost. A relayed call is Opus at roughly 32 kbps each way, about 56 kbps once packet
headers are counted. Each direction comes in from one caller and goes out to the other, so a call
sends about 112 kbps out of the box, **~50 MB per call-hour**, and takes as much in. Transfer
allowances meter the outbound half, so 1 TB a month covers about 20,000 relayed call-hours.

On a public Spool anyone can get a credential, so size the caps for the worst case, not the honest
one. `TURN_BPS_CAPACITY` (bytes/s, default 1600000 = 12.8 Mbps for the whole relay) bounds it:
saturated around the clock that is ~4 TB/month out, four times a 1 TB allowance. On a public Spool
without tickets, lower it to what you are willing to pay for; 400000 keeps the worst case near 1 TB.
`TURN_MAX_BPS` (16000 bytes/s per session) and the allocation quotas keep any one credential from
taking all of it.

The caps count allocations, not calls. coturn reserves `TURN_MAX_BPS` out of `TURN_BPS_CAPACITY` for
every allocation, used or not, which is why the default pool is exactly `TURN_TOTAL_QUOTA` (100) ×
16000: the two run out together. A phone can hold several allocations in one call, one per network,
address family and TURN URL it tries, so 100 allocations is anywhere from 100 concurrent relayed
calls down to a handful. Raise the quota and the pool together, and keep the pool a figure you can
pay for at saturation.

Memory is small: coturn idles in tens of megabytes, and the overlay caps it at 96 MB, which still
fits the 1 GB budget beside the tiny overlay's Spool and Caddy. CPU is per packet: a relayed call is
about 200 packets a second through coturn, twice that when both callers relay through the same box.
On a single shared core that competes with the Spool, so a relay meant to carry much more than the
defaults belongs on its own box, with `SPOOL_TURN_URLS` pointing at it.
`deploy/coturn/entrypoint.sh` runs there unchanged, without Caddy: `TURN_CERT_FILE` and
`TURN_KEY_FILE` point it at the box's own certificate and key (certbot's `live/` files, say), and
`TURN_TLS_PORT` moves `turns:` off 5349, to 443 if nothing else on the box holds it. Each allocation
takes one UDP port from the 840-port default range (49160–49999), which leaves room to raise
`TURN_TOTAL_QUOTA` without reopening the firewall; widen `TURN_MIN_PORT`/`TURN_MAX_PORT` (and the
firewall rule) if the quota ever passes it.

## Several TURN boxes

A Spool signs credentials for up to four TURN boxes: server 1 is `SPOOL_TURN_SECRET` and
`SPOOL_TURN_URLS`, and servers 2 to 4 are `SPOOL_TURN_2_*` through `SPOOL_TURN_4_*`. Phones measure
each box from where they are and allocate on the nearest, one box per call, so a second box adds its
quota to the first's instead of mirroring it (ADR 2026-10.u5f4). Phones nowhere near the Spool still
reach a box near them: a Spool in Europe can name a box in Los Angeles for its callers there.

- **One secret per box.** Each box's coturn holds its own `static-auth-secret`, and the Spool signs for
  a box with that box's secret alone, so a leaked secret mints credentials for one box, not all of
  them. Equal secrets are allowed, but they give that up.
- **`denied-peer-ip` on every box.** A credential holder can relay to any address the box can reach,
  so every box refuses loopback, private, link-local and CGNAT peers. Run each one with
  `deploy/coturn/entrypoint.sh`, which writes that list; a coturn configured by hand needs it added.
- **The host is a server's identity.** `hello` names each box by the `host:port` of its UDP URL, a
  phone names the one it wants in `turnreq`, and reads which box a credential is for from its URLs.
  With two or more boxes, each one's URLs must name a single host, and no two boxes may share one.
  Two coturn processes on one host are one box to every phone.
- **Server 1 is the fallback, not the nearest.** A client that predates several boxes asks without a
  host, and one that names a box the Spool does not list, and both get server 1. Keep it the box
  most of your callers would choose anyway, and keep it up: old clients have no other.
- **Every box needs a UDP listener phones can measure.** A phone sends a STUN Binding request to each
  box's UDP entry, port 3478 unless its `turn:` URL says otherwise, and coturn answers it without a
  credential. With two or more boxes, a box with only `turns:` or `transport=tcp` URLs is refused at
  boot. Open 3478/udp on every box's firewall, beside its relay range.
- **Restart-only.** Adding, removing or re-keying a box is a restart of the Spool, which reconnects
  its members, like any other TURN setting. A box's coturn restarts on its own schedule.
- **Capacity adds up, load does not move.** The Spool never probes a box. When the nearest one is
  full, it refuses the allocation, and the phone tries its next box once, before its offer or answer
  leaves (knit-next C-7.6-54). `knit_spool_turn_issued_total{server="<n>"}` shows how the choices fall.

The overlay's coturn (`docker-compose.turn.yml`) is always server 1. A further box runs
`deploy/coturn/entrypoint.sh` on a host of its own, as [What TURN costs](#what-turn-costs) describes.

## What casts cost

Casts (experimental, off by default, see the README) carry a walkie-talkie's chunks when two
phones have no radio path. Nothing is stored, so the cost is bandwidth alone, and it is small: a
talking phone sends a sealed chunk of about 800 bytes every 480 ms, about **1.8 KB/s** with the
record around it. The Spool sends it once to each other subscriber of the conversation, one for a DM,
so a walkie costs about **6 MB out per hour of talking** and as much in. A walkie is push to talk, one side at a time, so
an hour on the call screen is usually much less. 1 TB a month covers on the order of 100,000
talking-hours.

The worst case is set by the Spool-wide budget, not by honest use. `SPOOL_RATE_CASTS_TOTAL` (200
casts a second, burst 4×) bounds what comes in. What goes out is that times the cast size
(`SPOOL_MAX_CAST`, 2 KB) times each scope's other subscribers, which is about 400 KB/s per
listener at saturation. Anyone who learns a scope id can subscribe to it (spec §10.4), so a scope
can have more listeners than the pair, up to `SPOOL_MAX_SCOPE_SUBSCRIBERS`. Size the budget for what you will pay at saturation, as for
TURN. On a ticketed Spool only a scope a cast ticket has unlocked carries any, which keeps strangers'
casts off the bill.

CPU and memory are noise beside the store's: a cast is one decode, a few table reads and one
encode, and the Spool holds none of them.

## What signals cost

Signals carry typing cues live, on by default and with no ticket (see the README). Nothing is
stored, so the cost is bandwidth alone, and honest use is tiny. A phone that is typing sends at most
one cue every 8 seconds, a few hundred bytes sealed, and the Spool sends it once to each other
subscriber of the conversation. That is well under 100 bytes a second out while someone in a DM
types, and about 300 bytes a second while someone in a full group of eight does, a little more
when members have several devices.

The worst case is set by the Spool-wide budget. `SPOOL_RATE_SIGS_TOTAL` (200 sigs a second, burst
4×) bounds what comes in, apart from the casts' budget. What goes out is that times the sig size
(`SPOOL_MAX_SIG`, 8 KiB) times each scope's other subscribers, about 1.6 MB/s per listener at
saturation. No ticket narrows who may send one, and anyone who learns a scope id can subscribe to it
(spec §10.4), up to `SPOOL_MAX_SCOPE_SUBSCRIBERS` listeners a scope. On a metered link, lower `SPOOL_MAX_SIG` or `SPOOL_RATE_SIGS_TOTAL` to what you will
pay at saturation; typing needs well under 1 KiB a sig. `SPOOL_RATE_SIGS=0` turns signals off.

CPU and memory are noise, as for casts: a sig is one decode, a few table reads and one encode.

## What ticketed uploads hold

With `files` in `SPOOL_TICKET_GATES` (experimental, ADR 2026-10.h6pt), sending an attachment needs
the sender's own ticket, and each stored chunk counts against that holder's daily budget,
`SPOOL_TICKET_ATTACH_BYTES` (32 MiB by default) or less if the ticket says so. **It is an upload
budget, not a storage cap.** Attachments live as long as their scope's TTL, so one holder keeps at
most the budget times the number of days that fit in that window plus one. The scope's creator
picks the TTL, up to `SPOOL_MAX_TTL_MS`: that is **3 × 32 MiB = 96 MiB** at the clients' 48 h
default, but **8 × 32 MiB = 256 MiB** at the 7-day default ceiling. Budgets are memory only, so a
restart refills every one.

A ticket may also carry `am`, the largest attachment its holder may send (ADR 2026-10.h4ps). It is
in bytes of the sealed attachment and rounds down to whole 48 KiB chunks, so `am` = 262,144 admits
5 chunks. A larger `aput` is refused `err ticket` with `msg` `size` and costs nothing. `am` lowers
the per-attachment limit for that one ticket and never raises `SPOOL_MAX_ATTACH_BYTES`; the budget
above still bounds what the holder stores. `knit_spool_ticket_refused_total{reason="size"}` counts
the refusals, and `knit_spool_ticket_attach_bytes_charged_am_total` counts, out of
`knit_spool_ticket_attach_bytes_charged_total`, the bytes charged under tickets that carry `am`.

**If you gate `files`, set `SPOOL_MAX_TTL_MS` to the retention you intend to hold:
`172800000` (48 h) for the reference client**, which declares 48 h on every ordinary scope and
so loses nothing to it. The daemon's default stays 7 days, and a longer `ttlMs` is clamped to
the ceiling rather than refused, so the ceiling is the bound on what a holder keeps, not
whatever clients declare (ADR 2026-10.x9gq). `SPOOL_MAX_TTL_MS` is boot-only: change it in the
same restart as `SPOOL_MAX_ATTACH_BYTES`.

The disk stays bounded by `SPOOL_MAX_BYTES`, ticketed or not: past it the least-active scope is
shed whatever ticket stored it. What the budget gives is fairness. One holder's uploads can push
out only as much as their own budget, rather than everything other holders keep. Size the watermark
for the number of holders you expect to be active at once times what each may keep: 1,000 holders
at the default budget is up to ~94 GiB with a 48 h ceiling, or 250 GiB at 7 days. Attachments are also capped at `SPOOL_MAX_SCOPES` ×
`SPOOL_MAX_ATTACH_BYTES` (64 GiB at 4,096 scopes), and the lower of the two is what the disk must
hold. Receiving is never gated, so download egress is what holders stored times the members who
fetch it.

## Upgrading without a reconnect storm

Stopping a Spool closes every session at once, and a few thousand clients then redial together.
`docker exec knit-spool kill -USR1 1` puts it in drain instead: new upgrades are refused `503`
with a `Retry-After`, live connections keep being served, and a multi-homing client quietly uses
its other Spools. Drain, watch `knit_spool_connections_current` fall, then stop and upgrade.
Sending the signal again lifts the drain if you change your mind.

Use `docker exec`, never `docker kill --signal=USR1`: any `docker kill` marks the container
manually stopped whatever signal it sends, and `restart: unless-stopped` then skips it on the next
reboot — so the command you run to make an upgrade graceful is the one that quietly stops the Spool
coming back. The README's reload section has the detail.

The first start on a database written by 0.3.x or earlier runs one `VACUUM` to switch it to incremental
auto-vacuum. That rebuild takes about as long as copying the live data and needs about twice the
live data free on the data volume. Its temporary copy goes there too, never to `/tmp`, so a read-only
root with a small `/tmp` tmpfs is fine. A spool that has been running a while drops to its live size
on the spot.
With too little free space it logs a warning, boots unchanged, and tries again on the next start.

## Before you commit

- [ ] 1 GB of RAM or more, on a plan that isn't oversubscribed into uselessness.
- [ ] Included transfer you're comfortable with, and you've read the overage rate.
- [ ] A public IPv4 with inbound :80 and :443, and a DNS name already pointing at it. ACME issuance
      fails otherwise.
- [ ] Running TURN: 3478/udp, 5349/tcp and 49160–49999/udp open too — on the host firewall *and*
      any provider-side one. 3478/tcp only if `SPOOL_TURN_URLS` lists a `turn:…?transport=tcp` URL:
      the default hands out UDP and `turns:` alone (S-7.6-25), and STUN is UDP.
- [ ] A persistent volume for `SPOOL_DATA_DIR`, or a deliberate choice to run in memory.
- [ ] A region with a sane path to the people who'll use it, and ideally not the region their other
      Spool is in.
- [ ] Log rotation capped, so an access log can't fill a 25 GB disk.

## If you modify it

Knit Spool is AGPL-3.0-or-later. Running it unmodified imposes nothing on you. Running a modified
version that other people's clients connect to obliges you to offer those users the source of your
version, so publish the fork and point `SPOOL_SOURCE_URL` at it — `GET /source` then offers your
source instead of upstream's, and the offer stays correct without you having to remember it. The
[license section](README.md#-license) has the reasoning.
