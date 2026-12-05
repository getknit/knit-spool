---
id: "2026-12.6tee"
slug: shipped-proxies-offer-hybrid-post
title: "shipped proxies offer hybrid post-quantum TLS and fail closed without it"
date: 2026-12-04
topics: [tls, deploy, security]
---

# ADR 2026-12.6tee — shipped proxies offer hybrid post-quantum TLS and fail closed without it

Status: Accepted (2026-12-04)

**Context:** knit-next ADR 2026-11.d97g takes post-quantum key agreement into the clients because
of harvest now, decrypt later: whatever is recorded today is read the day a quantum computer breaks
X25519. Its Phase 1d puts the Spool's TLS on the hybrid group `X25519MLKEM768` and notes that the
daemon's JDK 21 cannot offer it, so TLS must end at a proxy that can. A Spool already works that way.
For a Spool, the content is sealed by the clients, but a classical TLS recording still gives up
the bearer token in `?k=`, entitlement tickets and every scope id a client touched.

Measured on 2026-12-04 with OpenSSL 3.5.6's `s_client -groups X25519MLKEM768:X25519`: the
production and lab Spools (Caddy) and the lab's coturn `turns:` on 5349 all negotiated
`X25519MLKEM768`. None of the shipped configs asked for it; each got it from its stack's default:

- `caddy:2-alpine` was Caddy 2.11.7 on OpenSSL 3.5.8, and Caddy offers the group by default from 2.10.
- The pinned `coturn/coturn:4.18.0-alpine` image carries `libssl3` 3.5.8.
- nginx's default (`ssl_ecdh_curve auto`) uses OpenSSL's own list. `nginx:stable` (OpenSSL 3.5.9)
  negotiated the hybrid group without the directive. Debian 12's nginx on OpenSSL 3.0.22 cannot
  offer it at all, and nothing tells the operator.

**Decision:** the two shipped nginx server blocks (`deploy/nginx.conf` and the OpenWrt package's
`nginx-knit-spool.conf`) set `ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1`. On
OpenSSL 3.5 this changes nothing: hybrid clients get the hybrid group, and X25519-only and
P-256-only clients still connect (both checked against `nginx:stable`). On an older OpenSSL, nginx
refuses the group and does not start. A proxy that quietly serves classical TLS is the failure this
guards against. The comment at the line names the ways out: a newer OpenSSL, the Caddy config, or
deleting the line knowingly.

The Caddyfiles set no `curves` list. Caddy's default already leads with the hybrid group, and a
fixed list would also freeze out groups Go adds later. They carry a comment saying why instead.

The first alternative a reader would reach for is OpenSSL's `?` prefix (`?X25519MLKEM768:…`), which
skips a group the library lacks and so would keep older hosts starting. OpenSSL 3.0 does not
understand the prefix: Debian 12's nginx rejected `?X25519MLKEM768` with the same error as the bare
name. Even where it works, it would bring back the silent classical fallback this ADR rules out.

**Consequences / limits:** copying `deploy/nginx.conf` onto Debian 12 or Ubuntu 24.04, which ship
OpenSSL 3.0, now ends in an nginx that will not start until the operator chooses. That is the cost.
OpenWrt 25.12's `libopenssl3` is 3.5.9 (read off the OpenWrt One), so the router's nginx-ssl can
offer the group. A 24.10 router on an older OpenSSL meets the same refusal.

This covers only the Spool's and TURN's TLS. It does not cover the ticket issuer's TLS (the
coordinator's), the clients' side of the handshake, DTLS-SRTP media, or the Ed25519 ticket signature.
The ticket signature is a spec change listed for Knit's next wire break. `SECURITY.md`'s section on a
recording kept for a quantum computer says what a Spool exposes to that adversary, and `HOSTING.md`'s
"Post-quantum TLS" has the operator's `s_client` check.

`ProxyConfigTest.everyShippedProxyConfigOffersHybridPostQuantumKeyExchange` guards this. It fails
if an nginx config in its list stops leading `ssl_ecdh_curve` with `X25519MLKEM768`, or if a
Caddyfile gains a `curves` line that does not lead with `x25519mlkem768`.
`everyProxyConfigInDeployIsOneThisTestKnows` makes a new proxy config in `deploy/` join that list.
