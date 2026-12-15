---
title: 'Why a Man with Five Self-Built Nodes Still Wants One Small European NAT Box'
date: 2026-12-15T16:40:00+08:00
draft: false
categories: ['科技']
tags: ['natbox', 'VPS', 'Hysteria2', 'NAT']
description: 'Written for the natbox contest. I already run my own nodes in five countries, so why would a tiny NAT VPS in Europe interest me? Because of one word: UDP.'
cover:
  image: 'images/natbox-contest.svg'
  alt: 'A small server box illustration for the natbox contest entry'
  relative: false
---

*Written for the [natbox contest](https://natbox.io/contest) (sponsored link). This post will stay online for at least three months after 20 December 2026, as the rules require.*

Let me be honest up front: as I write this, I do **not** have a natbox server yet. I have not won anything, I have not been given a trial, and there are no benchmark numbers in this post that I invented to look impressive. What I do have is a very specific problem, and natbox is one of the few small hosts I have found that actually solves it on paper. This post explains the problem, the filter I apply to every "free server" I see, and exactly what I would do with a Box if I won one.

## My starting point: five countries, one phone, mobile data

I live in a small county town in Shaanxi, China. My phone is on China Mobile, and over the past months I have built my own personal proxy nodes in five countries: South Korea, the United States, the Netherlands, Finland and Singapore. They are all for my own devices only — nothing public, nothing shared.

Every node I build follows the same recipe, which I call **dual mode**:

1. **Speed mode: Hysteria2.** It runs over UDP/QUIC, and on a lossy cross-border mobile connection it is dramatically faster than anything TCP-based. My Korean node is the daily driver for exactly this reason.
2. **Conservative mode: VMess over WebSocket + TLS.** Slower, but it looks like ordinary HTTPS traffic and can be fronted by a CDN with preferred IPs, which helps a lot on China Mobile routes.

If a server can only do the second mode, it is a backup. If it can do both, it earns a permanent place in my subscription.

## The filter: UDP, or it doesn't count

That recipe creates a hard filter that kills almost every free offer I find:

- **Free container platforms (Render, Vercel and friends)** give you an HTTPS endpoint and WebSocket. No UDP at all. My Singapore node lives on such a platform: perfectly usable as a conservative-mode backup at around 40 Mbps through a CDN, but Hysteria2 is impossible there, and the free tier sleeps after 15 idle minutes.
- **Free game-server hosts** look tempting — real machines, real ports — but I checked one popular one's current terms this week: proxy and VPN software is allowed on paid servers and explicitly **banned on the free plan**, with scanning and account termination. A node you can be banned for running is not a node.
- **Oracle Cloud Always Free** is the gold standard: permanent, generous, UDP works, my Korean and American nodes run there. But the good ARM shapes are chronically out of capacity, and I have stopped hammering the API for one because the account itself is too valuable to risk.
- **One-month free trials** everywhere else: by the time a node is tuned and trusted, it expires. I like things that last.

So the checklist for a new node host is short and brutal: forwarded **UDP** ports, personal VPN use **allowed in writing**, no card required to start, and a price or prize that makes it **long-term**, not a demo.

## Where natbox fits

natbox is a small independent NAT VPS host in Europe. The Box plan — the contest prize — is 1 GB RAM, 1 shared core, 10 GB SSD, **20 forwarded IPv4 ports, TCP and UDP**, a routed /80 of IPv6, and 500 GB of traffic a month, normally $12 a year.

Three things stand out to me:

1. **UDP forwarding is a headline feature, not an afterthought.** Each port in your block forwards both TCP and UDP to the same port inside the server. For Hysteria2 that is the whole ballgame: one forwarded UDP port for speed mode, one forwarded TCP port for the conservative mode, SSH on the first port, and 17 ports left over.
2. **Personal VPN use is openly allowed.** Their own site lists "personal VPN" as a normal use case. After reading terms that ban proxies on free tiers and scan for them, a host that says "yes, that's fine, just don't abuse it" is genuinely rare at this price.
3. **No payment details to start.** The free trial needs only a confirmed email. I cannot easily pay foreign hosts — no international card that works for this — so "no card to begin" is not a nicety, it is the difference between trying and not trying.

## The honest downsides

Criticism doesn't lose points, the contest page says, so here is mine:

- **Shared IPv4.** My exit IP would be shared with other tenants. If a neighbour misbehaves, the address can land on blocklists through no fault of mine. For a personal node that is acceptable; for anything reputation-sensitive it would not be.
- **Europe is far.** From my phone, a server in France or Germany means roughly 180–250 ms before anything else happens. That will never beat Seoul. This would be a European backup and a "new country" node, not a daily driver — and I would rather say that plainly than pretend otherwise.
- **The trial is small and scarce.** 256 MB of RAM runs sing-box fine, but free slots are released in small drops on Telegram and vanish in minutes. I decided a one-month trial was too short to chase; a twelve-month Box is a different proposition entirely, which is why I am writing this instead of refreshing a claim page.
- **NAT means your ports are your ports.** No choosing 443 because you feel like it; services live inside your assigned block. My dual-mode recipe survives that easily, but anyone needing standard ports should know before they sign up.

## If I win: the exact plan

No vague promises — here is the build, the same one I run elsewhere:

1. Debian, sing-box as a systemd service, nothing else heavy. 1 GB RAM with no swap means discipline: the node idles at a few dozen megabytes, and that is all it will ever do.
2. **Hysteria2** on one forwarded UDP port, bandwidth fields set generously (I learned the hard way that declaring 50 Mbps caps you near 25 — the brutal congestion controller only uses about half of what you declare).
3. **VMess + WebSocket + TLS** on one forwarded TCP port as the conservative mode, behind a domain, so it can use CDN preferred IPs if the direct route to Europe is poor on China Mobile.
4. Both modes added to my Clash-format subscription as a named pair — "France/Germany speed" and "France/Germany conservative" — imported directly into my phone client.
5. **Honest measurements, published as a follow-up:** latency from my phone on mobile data and home Wi-Fi, single-connection download through each mode, evening-peak versus morning, and a week of stability notes. If UDP forwarding turns out not to work from my network, I will write that too.

## Who this is for

If you need a dedicated IPv4, standard ports, or a server near Asia, natbox is not your answer and this post is not trying to sell it to you. But if your filter looks like mine — UDP or nothing, VPN allowed in writing, no card to start, long-term or don't bother — then a small European NAT box with twenty honest ports is a surprisingly rare thing. That is why a man with five nodes still wants a sixth.

*Contest disclosure again, because readers deserve it twice: this is an entry in the [natbox contest](https://natbox.io/contest) (sponsored). I have no natbox server at the time of writing; everything above about their plans comes from their public pages, and everything about my own nodes is my real setup, minus the addresses.*
