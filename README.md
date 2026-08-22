# Return Fraud Risk-Scoring System
**Independent Product Case Study** | Modeled on Flipkart's returns platform

> Not affiliated with or reviewed by Flipkart. Built on public industry research and reporting.

---

## Problem

E-commerce return fraud costs the industry **$100B+ globally every year**, with **9–14% of all returns** estimated to be fraudulent — patterns like empty-box claims, "delivered but disputed" disputes, wardrobing (wear-and-return), and item-swap returns. Return-abuse rates have risen **48% since 2024**.

Today, fraud is mostly caught **after the fact** through manual checks — slow, costly, and covering only a fraction of returns. There's no system that flags a suspicious return **before approval**, using patterns already sitting in existing data.

## Current State

Flipkart already addresses this manually: for returns over ₹5,000, an Ekart hub employee physically checks the packaging seal once the item is back in the warehouse. This works, but only for high-value items, requires a human at the warehouse, and happens **after** the refund decision is already pending — it doesn't scale.

## Market Research

- **5–10%** of customers are serial returners, yet drive **30–40%** of return volume
- **52%** of refund-abuse reports are "delivered but disputed" claims
- India's reverse logistics market is projected at **₹39.81B by 2027** (6.15% CAGR)

Fraud isn't random — it concentrates in predictable, targetable patterns, which makes a rules-and-scoring approach viable.

## Stakeholder Mapping

| Team | Stake |
|---|---|
| **Operations** | Manual review is labor-intensive and can't scale during sale season |
| **Customer Experience** | 92% of shoppers return-buy when returns are easy — over-flagging risks trust |
| **Finance** | Processing a return costs ~66% of item value; false approvals compound losses |
| **Legal/Compliance** | Consumer Protection Rules 2020 hold platforms liable — wrongful denials carry legal risk too |

**Design challenge:** catch fraud aggressively enough to matter financially, without creating friction that costs more in trust than the fraud itself.

## Proposed Solution — Phased Roadmap

A phased rollout, not a big-bang ML launch:

1. **Rule-Based Flags** (MVP, weeks) — return-rate history, reason-vs-pattern mismatch, delivered-but-disputed claims, high-value + fast-return combos
2. **Risk-Scoring Model** (trained on Phase 1 labeled flags) — scores each return 0–100, explainable and auditable outputs
3. **Tiered Action Routing** (scale) — adds device/account-linking signals, continuously retrained on outcomes

## System Design

**Inputs:** Order & return history · Delivery & tracking data · Item/category data · Device & account signals
**Output:** Risk Score (0–100) + Recommended Action

**Sample data contract:**

| Field | Type | Example |
|---|---|---|
| `order_id` / `return_id` | string | FLPKT-9834217 |
| `customer_return_rate_90d` | float (0–1) | 0.42 |
| `delivery_confirmed` | boolean | true |
| `risk_score` | int (0–100) | 78 |
| `recommended_action` | enum | manual_review |

## Product Decision — Tiered Routing, Not a Blanket Block

| Tier | Score | Action |
|---|---|---|
| **Low Risk** | < 30 | Auto-approve instantly — no friction for the honest majority |
| **Medium Risk** | 30–70 | Light verification — quick in-app photo or confirmed reason |
| **High Risk** | > 70 | Targeted manual review — routed to the same human check, now focused on ~10–15% of returns instead of all |

## Success Metrics

Fraud $ recovered · False-positive rate · Manual review volume · Auto-approval rate · Customer complaint rate · Review SLA

## Projected Impact (Illustrative)

Modeled using industry benchmarks, not Flipkart's actual data — sized the way a PM would before greenlighting engineering work.

- **Return volume by tier:** ~70% auto-approved, ~20% light verification, ~10% manual review
- **Threshold calibration** (catch rate vs. false-positive trade-off): at a score threshold of 30, the model catches **85%** of fraud while flagging **34%** of legitimate customers — used to reason about where to set the operating threshold

## Why It Wins

- **No Retrofit** — built on order, delivery, and account data platforms already collect; no new hardware or infra
- **Explainable First** — ships as auditable rules before ML; every flag can be justified, not a black box
- **Frictionless Majority** — ~70% of returns still auto-approve instantly; only real risk reaches a human

---

*Shivanee Shrivas · Product Case Study · 2026*
