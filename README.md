# IT7: The Low-Key Canadian VPS Giant Behind BandwagonHost — Reliable Performance, Prices That Don't Sting

There's a funny thing about how people discover BandwagonHost. It usually goes like this: someone posts in a developer forum at 2 AM, frustrated that their VPS keeps dropping packets during peak hours. Three replies in, someone mentions "IT7" or "搬瓦工," and the original poster goes silent for a while — because they're already reading reviews.

That's the BandwagonHost story. No massive ad campaigns. No flashy homepage animations. Just a VPS brand that keeps getting whispered about in the right circles.

So who exactly is IT7? And is BandwagonHost actually worth the hype in 2026? Let's walk through it like a conversation, not a sales brochure.

---

## The Company Behind the Name

IT7 Networks Inc. is a Canadian technology company that's been in the hosting game since 2004. They operate under multiple brands across North America and Europe, but the one that became a cult favorite — particularly among developers who need reliable connections between Asia and the rest of the world — is BandwagonHost.

The name "搬瓦工" (bān wǎ gōng, literally "tile-moving worker") stuck in Chinese communities because it captured the brand's ethos: humble, hardworking, gets the job done. No fancy branding. No enterprise sales team. Just servers that run.

What's unusual about IT7's approach is that they own their hardware and IP space outright. They're not reselling rack space from a bigger provider. Every AMD EPYC server in Hong Kong, every 10 Gbps CN2 GIA link in Los Angeles — that's their own infrastructure. It means less overhead, and it means the price you pay goes toward actual hardware, not middlemen.

---

## The Network Trick That Made Everything Click

Here's the thing most people miss when they first look at BandwagonHost pricing: you're not just buying storage and RAM. You're buying *routing*.

Standard VPS providers route traffic over public internet paths — the digital equivalent of a crowded highway at rush hour. During peak evening hours, latency spikes, packets get lost, and your users notice. IT7's BandwagonHost took a different route (literally): they built their infrastructure around CN2 GIA, China Telecom's premium Global Internet Access network.

IP transit on CN2 GIA infrastructure costs upwards of $80–$120 per Mbps per month at wholesale. BandwagonHost is essentially offering that enterprise-level routing at consumer-friendly prices. The result? Ping times from mainland China drop from 300ms+ on regular routes to around 158ms on CN2 GIA, with essentially zero packet loss even during peak hours.

For anyone running services that touch Chinese audiences — content delivery, APIs, proxies, web apps — that difference isn't cosmetic. It's the whole ballgame.

---

## What the IT7/BandwagonHost Infrastructure Actually Looks Like

As of 2026, BandwagonHost operates 21+ data centers across North America, Asia, Europe, the Middle East, and Oceania. Some highlights:

- **Los Angeles**: Multiple facilities (DC2, DC3, DC4, DC6, DC8, DC9) — 8 × 10 Gbps CN2 GIA/CTGNet links across two data centers, plus Google peering
- **Hong Kong**: Equinix HK2 and MEGA2 facilities with AMD EPYC + NVMe RAID-10, single-digit millisecond latency to mainland China
- **Japan**: Osaka (Softbank) and Tokyo (CN2 GIA) in Equinix TY8, covering all three major Chinese carriers
- **Vancouver, Canada**: AMD high-frequency CPUs with NVMe storage
- **Amsterdam, Netherlands**: European presence for EU-focused projects
- **Dubai, UAE**: For Middle East connectivity
- **Sydney, Australia**: Asia-Pacific coverage

All nodes are monitored every minute. Weekly security audits run on the network. The staff monitors everything around the clock — not as a marketing claim, but because IT7 built the monitoring system themselves (same as they built the KiwiVM control panel from scratch).

Speaking of KiwiVM: it's their proprietary VPS management panel. It's not the prettiest interface you'll ever see, but it handles everything that actually matters — start/stop, OS reload, emergency console, rDNS management, data center migration, snapshots, API access, and usage statistics. One-click OS reinstall without opening a support ticket. Migrate between data centers without calling anyone. It just works.

👉 [Browse all BandwagonHost plans powered by IT7 infrastructure](https://bwh81.net/aff.php?aff=77528)

---

## The Plans — All of Them, No Skipping

One thing people appreciate about IT7/BandwagonHost: the pricing is transparent. No hidden fees, no sneaky renewal bumps. In fact, longtime customers often pay *less* than new customers because BandwagonHost grandfathers in old pricing — a practice that's basically unheard of in hosting. It's why some plans get nicknamed "heirlooms" (传家宝) in Chinese forums.

Here's a comprehensive look at what's currently available:

### Full Plan Comparison Table

| Plan | CPU | RAM | Storage | Bandwidth | Network | Price | Purchase |
|---|---|---|---|---|---|---|---|
| **KVM 20G** | 2 vCPU | 1 GB | 20 GB RAID-10 SSD | 1 TB/mo | 1 Gbps | $49.99/yr |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=57) |
| **KVM 40G** | 3 vCPU | 2 GB | 40 GB RAID-10 SSD | 2 TB/mo | 1 Gbps | $52.99/6mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=58) |
| **KVM 80G** | 4 vCPU | 4 GB | 80 GB RAID-10 SSD | 3 TB/mo | 1 Gbps | $19.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=59) |
| **KVM 160G** | 5 vCPU | 8 GB | 160 GB RAID-10 SSD | 4 TB/mo | 1 Gbps | $39.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=60) |
| **KVM 320G** | 6 vCPU | 16 GB | 320 GB RAID-10 SSD | 5 TB/mo | 1 Gbps | $79.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=61) |
| **CN2 GIA-E Basic** | 2 vCPU | 1 GB | 20 GB SSD | 1 TB/mo | CN2 GIA | $49.99/qtr ($169.99/yr) |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=87) |
| **CN2 GIA-E Standard** | 3 vCPU | 2 GB | 40 GB SSD | 2 TB/mo | CN2 GIA | $89.99/qtr ($299.99/yr) |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=88) |
| **CN2 GIA-E Advanced** | 4 vCPU | 4 GB | 80 GB SSD | 3 TB/mo | CN2 GIA | $56.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=89) |
| **Hong Kong CN2 GIA Basic** | 2 vCPU | 2 GB | 40 GB SSD | 500 GB/mo | CN2 GIA | $89.99/mo ($899.99/yr) |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=95) |
| **Hong Kong CN2 GIA Standard** | 4 vCPU | 4 GB | 80 GB SSD | 1 TB/mo | CN2 GIA | $139.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=96) |
| **Tokyo CN2 GIA Basic** | 2 vCPU | 2 GB | 40 GB SSD | 500 GB/mo | CN2 GIA | $49.99/mo ($499.99/yr) |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=100) |
| **Tokyo CN2 GIA Standard** | 4 vCPU | 4 GB | 80 GB SSD | 1 TB/mo | CN2 GIA | $79.99/mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=101) |
| **Osaka CN2 GIA Basic** | 2 vCPU | 2 GB | 40 GB SSD | 500 GB/mo | CN2 GIA | $49.99/mo ($499.99/yr) |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=105) |
| **Dubai Basic** | 2 vCPU | 1 GB | 20 GB SSD | 1 TB/mo | Premium | $49.99/3mo |  [Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=110) |

> **Note**: CN2 GIA-E plans allow free migration between 13+ data centers including Hong Kong and Tokyo locations after purchase — making them exceptional value compared to buying dedicated HK/JP plans.

---

## Saving Money: The IT7 Promo Code Situation

BandwagonHost doesn't run flash sales every week, but they do something arguably better: recurring discount codes that apply to renewals, not just your first order. So you're not getting suckered with a low intro price that doubles when you renew.

The most consistently verified code for 2026 is **BWHCGLUKKB**, which gives about **6.78% off** all plans across all billing cycles. On the $169.99/year CN2 GIA-E plan, that saves you roughly $11.50 — not life-changing, but not nothing either. Stack it with an annual plan and you're looking at consistent savings every year with zero effort.

Other codes floating around:
- **BWHCCNCXVV** — another 6.78% recurring discount (also verified working)
- **ireallyreadtheterms8** — 5.5% recurring discount
- **BWHNCXNVXV** — 7% off sitewide
- **BWH3MNP2CG5J** — 5.39% recurring discount

Use one code per order. Enter it at checkout in the "Promotional Code" field, hit validate, watch the number go down.

👉 [Apply your promo code at checkout here](https://bwh81.net/aff.php?aff=77528)

---

## Who Should Actually Buy This

The honest version: BandwagonHost is self-managed. There's no cPanel, no phone support, no hand-holding. You need to know (or be willing to learn) basic Linux server management. If that's not you, look elsewhere.

But if you're comfortable with a command line, here's who gets the most value from IT7's infrastructure:

**Personal website owners / bloggers**: The $49.99/year KVM plan is one of the most absurd value propositions in VPS hosting. For a dollar a week, you get a real server with root access, 1 TB of bandwidth, and 99.9% uptime on enterprise hardware.

**Developers and small teams**: Multiple test environments, clean API access through KiwiVM, free snapshots before every "hold my beer" deployment. The CN2 GIA-E plan at $169.99/year is the go-to for teams with any China-facing traffic.

**Businesses serving Chinese audiences**: This is where IT7's infrastructure genuinely earns its keep. The CN2 GIA routing delivers consistent performance to Chinese users even during the 8 PM congestion window when every other provider buckles.

**Learning / experimentation**: A cheap VPS with full root access and over 20 OS templates is a fantastic sandbox. Spin up Docker, experiment with Kubernetes on a small scale, practice networking — all without touching your main environment.

---

## The IT7 Experience After the Purchase

Something worth mentioning that doesn't show up in spec sheets: BandwagonHost doesn't auto-charge you. They notify you, you renew manually. No surprise charges on your card. For budget-conscious users, that's actually a meaningful feature.

Bandwidth overages? Your VPS gets suspended until the month resets — no overage charges. You can also upgrade your plan through the KiwiVM panel if you need more.

Data center migration is free and takes a few clicks. The bandwidth cost equals your disk size (so a 20 GB disk migration uses 20 GB of your bandwidth allowance), but that's the only cost. This flexibility means you can test a Hong Kong location, decide it's too expensive for your use case, and migrate to a Los Angeles CN2 GIA-E — all without opening a support ticket.

Operating systems? Over 20 templates including AlmaLinux, Rocky Linux, CentOS, Debian (including Debian 13), Ubuntu, Fedora, and more. Custom ISO support is available on request.

The only thing BandwagonHost won't help you with: your WordPress configuration. They handle infrastructure and network issues; server-level stuff is on you.

---

## The Bottom Line on IT7 and BandwagonHost

IT7 Networks built something that's increasingly rare in the hosting industry: a company with longevity, honest pricing, and infrastructure that backs up what the marketing says.

BandwagonHost isn't trying to be the cheapest provider (though the entry plans are genuinely competitive). It's not trying to win design awards. What IT7 is doing — and has been doing since 2004 — is running good servers and not doing anything weird with the pricing.

In 2026, that's actually a differentiator.

If you need a VPS for a personal project, a dev environment, or anything that touches Chinese traffic: the CN2 GIA-E plan at $49.99/quarter is where most users land and where most users stay. It's the sweet spot of IT7's catalog — premium routing, multi-datacenter flexibility, and a price that doesn't require a business case to justify.

👉 [See current IT7 / BandwagonHost plans and availability](https://bwh81.net/aff.php?aff=77528)

---

*All pricing reflects current rates. Use promo code **BWHCGLUKKB** at checkout for a 6.78% recurring discount on any plan.*
