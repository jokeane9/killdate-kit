# Supplier Comms OS — Thesis Brief

**One-liner:** Gorgias for supplier comms. Multi-channel ingestion (Gmail + WhatsApp + WeChat screenshots + voice) into unified supplier state, surfaced as a daily briefing for DTC ecom founders.

**Date:** 2026-05-22
**Status:** Hypothesis. Not yet validated.

---

## The wedge

DTC ecom founders run supplier relationships across 4+ channels: email POs, WeChat daily back-and-forth, WhatsApp with freight forwarder, Slack internal. Nothing connects. The operational reality — lead time slips, cost drift, quality issues, capacity warnings — lives in unstructured messages across channels. No tool aggregates it.

Existing inventory tools (Cogsy, Prediko, Inventory Planner) handle the **outbound** side: forecast → PO → send. The **inbound** side — what the supplier actually replies — is invisible to them.

The wedge: ingest the inbound across all channels, structure it, surface what's drifting.

---

## Why this isn't already solved

- **Anvyl tried the supplier-portal version.** Acquired by Sage Oct 2024. Supplier-side adoption was the wall.
- **Corvera (YC W26) is doing it for $50M+ ARR CPG brands.** $33k MRR in 4 weeks, 130% WoW, $4.2M raised. Upmarket of DTC SMB.
- **Cogsy / Prediko / Genie own the outbound.** None building the inbound. Genie absorbed by Doss Aug 2025.
- **Gmail Gemini / Shopify Sidekick** — generic summarization. No vertical taxonomy, no multi-channel, no writeback to specialist tools.
- **Nobody is doing multi-channel supplier comms ingestion at the DTC SMB tier.**

---

## The structural precedent

**Gorgias for supplier comms.** Gorgias built unified multi-channel customer comms for ecom: email + chat + Instagram + WhatsApp + SMS into one inbox per customer. $300M+ ARR. The supplier-side mirror has the same architecture and is unoccupied.

This is the pitch line, the architectural model, and the competitive frame all in one.

---

## ICP

US-based DTC brand, **$1-5M GMV**, sourcing primarily from China (WeChat-dominant relationships), 1-3 person ops team, post-PMF, pre-ops-hire.

Channel split for this ICP (estimate):
- WeChat: 35-50% of message volume (daily ops)
- Email: 20-30% (formal POs, invoices, customs docs)
- WhatsApp: 20-30% (forwarders, non-Chinese factories)
- Slack/other: 5-10% (internal)

Email-only ingestion misses the operational reality. Multi-channel is the unlock.

---

## Architecture

Four layers. Channels disappear after layer 1.

1. **Channel-agnostic ingestion** — Gmail API, WhatsApp Business API, forwarding inbox (universal fallback), screenshot upload (WeChat / Alibaba in-app), voice memo (Whisper)
2. **Canonical event normalization** — every message → same event shape regardless of source
3. **Unified supplier state** — per supplier, per PO, per SKU, per relationship
4. **Daily briefing surface** — email digest (primary), dashboard (secondary), optional writeback to Prediko/Cogsy/Shopify

---

## MVP scope (1-week throwaway)

Three features. No more.

1. **In-flight PO board across all factories** — solves disorientation
2. **Cash flow calendar of supplier obligations** — solves money anxiety
3. **Lead time creep + reorder prompts** — solves stockout fear

Plus the always-on ingestion of: forwarding address + screenshot upload (captures WeChat without API).

Fork [inbox-zero](https://github.com/elie222/inbox-zero) (MIT). Use [unstructured.io](https://github.com/Unstructured-IO/unstructured) for PDFs. Prediko API for optional writeback. Run on one real brand for 30 days.

---

## Pricing strategy

- **Free / $19** — basic ingestion + daily digest (acquisition layer)
- **$49-99** — alerts + Prediko/Cogsy writeback (LTV layer)
- **$199+** — fleet benchmarks once customer base supports it (margin layer)

Maximum customers > maximum margin in early phase. Data network effect is the long-term moat.

---

## Kill criteria

- 30-day pilot on real brand produces <5 "this saved me 20 min" moments per week → kill
- Cannot find 10 brands willing to forward supplier emails for free trial within 4 weeks → kill
- Corvera launches SMB tier (sub-$10M ARR ICP) in <12 months → reassess shape
- Shopify ships native multi-channel supplier comms in core → kill
- 90 days post-launch <20 paying customers at $49+ → kill

---

## Honest risks

- **MCP+Claude commoditizes for technical founders.** Window: ~24-36 months. Non-technical founders (80% of ecom) won't DIY MCP. They're the actual buyer.
- **Shopify App Store distribution is brutal.** No moat from a single-feature app launch.
- **Trust gap on LLM-extracted PO data.** Mitigation: every surfaced claim links to source message.
- **Supplier-data network effect is the real moat** — takes 200+ customers to matter. Pre-moat business has to survive on UX alone.
- **WeChat direct integration is impossible** for a Western SaaS. Screenshot fallback is the only realistic path.

---

## Frames ruled out

- **AI chief of staff for ecom founder inbox** — gets absorbed by Gmail Gemini + Shopify Sidekick on 24-month clock
- **Supplier portal (Anvyl model)** — supplier-side adoption wall already proven
- **Pure data infrastructure / fleet intelligence first** — chicken-and-egg, no acquisition path
- **Prediko writeback as the wedge** — too narrow; product should stand alone
- **Head-on competition with Cogsy/Prediko on forecasting** — losing fight on data scale, distribution, App Store moat, Shopify-absorption risk

---

## Comparables

- **Gorgias** — the architectural model. $300M+ ARR. Multi-channel customer comms.
- **Anvyl → Sage Supply Chain Intelligence** — the failed supplier-portal version
- **Corvera** — the upmarket competitor ($50M+ ARR brands)
- **Klaviyo** — channel-agnostic ecom-vertical ingestion that started narrow
- **Plaid** — the data-acquisition-via-utility-wedge pattern

---

## Next concrete moves

1. Build 1-week MVP — fork inbox-zero, wire Gmail OAuth + screenshot upload + Prediko API + daily digest
2. Run on 1 real brand 30 days
3. Validate: "send me tomorrow's" vs "meh, I'd just ask Claude"
4. If signal: DM 15 brands from [9operators.com](https://www.9operators.com/); recruit 5 free pilots
5. Decide phase 2 (multi-channel, multi-tenant, billing) only after pilot signal

---

## Open questions before any code

- How many ecom founders are technical enough to DIY MCP+Claude today, and how does that trend in 24 months? (Buyer pool definition.)
- What's the actual screenshot UX flow that founders will adopt? (WeChat capture is the riskiest UX assumption.)
- Does Prediko's API allow the writeback granularity needed, or do we need partnership?
- Is the China-sourcing ICP narrow enough to be a marketing wedge, or does it artificially shrink TAM?
