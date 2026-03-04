# Product Marketing Context

*Last updated: 2026-03-03*
*Brand: Stratum — Mock brand created for demonstration purposes*

---

## Product Overview
**One-liner:** Website analytics that respects your visitors' privacy — and your sanity.
**What it does:** Stratum is a lightweight, cookie-free analytics platform that gives developers and founders real-time insight into website traffic without GDPR headaches, slow page loads, or opaque data practices. Drop in one script tag, get a beautiful dashboard in minutes.
**Product category:** Website analytics / privacy analytics (customers search "Google Analytics alternative," "cookie-free analytics," "GDPR-compliant analytics")
**Product type:** SaaS
**Business model:** Freemium. Free up to 10k pageviews/month. Paid tiers: Maker ($9/mo), Studio ($29/mo), Scale ($99/mo). Annual discount 20%.

---

## Target Audience
**Target companies:** Indie developers, small SaaS companies (1–50 employees), digital agencies, privacy-conscious e-commerce brands, EU-based web businesses
**Decision-makers:** Founders, lead developers, head of growth, product managers
**Primary use case:** Replace Google Analytics with something that doesn't require a cookie banner, loads instantly, and shows real-time data without sampling
**Jobs to be done:**
- "Help me understand where my traffic comes from without violating my users' privacy"
- "Let me launch fast without spending 2 hours on GDPR compliance"
- "Show me what's actually happening on my site right now, not a sampled estimate"
**Use cases:**
- SaaS landing page + marketing site tracking
- Blog/content site analytics
- E-commerce funnel analysis without third-party cookie deprecation issues
- Agency client reporting dashboards

---

## Personas

| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| The Builder (indie dev/maker) | Shipping fast, staying lean, not dealing with legal BS | GA4 is confusing, overkill, and needs cookie consent | One script tag, instant setup, no cookies needed |
| The Founder | Growth metrics, investor-ready data, team dashboards | Compliance risk from GA, data sampling, slow reports | Clean real-time data, shareable dashboards, GDPR by default |
| The Agency Lead | Client reporting, multi-site management, white-label | Managing GA for 20+ clients is painful | Multi-site dashboard, client share links, clean exports |

---

## Problems & Pain Points
**Core problem:** Google Analytics 4 is complex, slow, cookie-dependent, and a legal liability — but the alternatives either lack features or cost too much.
**Why alternatives fall short:**
- Google Analytics: Cookie consent required, slow to load, confusing UI, data sampling, banned in some EU countries
- Plausible: Good but expensive at scale; no event tracking depth
- Fathom: Great privacy stance but limited dashboard flexibility
- Self-hosted (Matomo, Umami): Requires infra management, dev time, maintenance
**What it costs them:**
- €20M+ GDPR fines risk for non-compliance
- 50–200ms page load added by GA script
- Hours lost setting up consent management platforms
- Lost data due to ad blockers blocking GA (avg 30–40% of dev audiences)
**Emotional tension:** "I'm trying to build something, not become a compliance lawyer. I just want to know if my site is working."

---

## Competitive Landscape
**Direct:** Plausible Analytics — falls short because expensive at scale, no funnel analysis, no event replay
**Direct:** Fathom Analytics — falls short because limited dashboard customization, no team features on lower plans
**Secondary:** Google Analytics 4 — falls short because requires cookies/consent, loads slow, banned in Austria/France/Italy for EU data transfer violations
**Indirect:** Not tracking at all — falls short because founders fly blind, can't make data-driven decisions
**Indirect:** Hotjar/FullStory — different problem (session recording), not page analytics; expensive and privacy-invasive

---

## Differentiation
**Key differentiators:**
- Cookieless by architecture (not by configuration) — no cookie banner ever needed
- Loads in under 1KB (vs Google Analytics 45KB+)
- Blocked by <3% of ad blockers (vs 40%+ for GA)
- Real-time data, no sampling, ever
- Shareable public dashboards (great for open startups)
**How we do it differently:** We use fingerprint-free, sessionized event aggregation — no personal data is ever collected or stored. Not "privacy-mode" GA — privacy is the architecture.
**Why that's better:** You get accurate data AND compliance AND fast load times. You don't have to choose.
**Why customers choose us:** They're tired of setting up cookie consent for every new project. With Stratum, the answer to "is this GDPR compliant?" is always yes.

---

## Objections

| Objection | Response |
|-----------|----------|
| "Is it as powerful as Google Analytics?" | It's not trying to be. GA is built for enterprise ad attribution. Stratum is built for product decisions — traffic sources, top pages, conversions, real-time. For 95% of indie sites, you don't need GA's complexity. |
| "Will it track everything GA tracks?" | All the essentials: pageviews, sessions, referrers, UTM params, custom events, goals, funnels. No individual user tracking (by design). |
| "What if I need to switch back?" | Export your data as CSV anytime. We don't hold it hostage. |
| "Is $9/mo worth it vs free GA?" | GA is free because you pay with your users' data. Stratum is $9 because we're not in the surveillance business. |

**Anti-persona:** Enterprise companies that need multi-touch ad attribution, deep CRM integration, or individual user journey tracking. Stratum isn't for them.

---

## Switching Dynamics
**Push:** GA4 is confusing and feels like a GDPR time bomb; cookie banners hurt conversion; ad blockers skew data
**Pull:** One-line setup, instant real-time dashboard, no legal risk, accurate data
**Habit:** "GA is free and I've been using it for years" — inertia, existing integrations, familiarity
**Anxiety:** "Will I lose historical data?" / "Will it track everything I need?" / "Is a small tool reliable enough?"

---

## Customer Language
**How they describe the problem:**
- "I'm tired of setting up cookie consent on every project"
- "GA4 is a mess — I can't find anything"
- "My ad blocker data is probably way off"
- "I got a GDPR inquiry and panicked"
**How they describe us:**
- "It's like GA but for people who actually care about their users"
- "Set it and forget it analytics"
- "Clean, simple, no BS"
**Words to use:** simple, instant, accurate, private, real-time, lightweight, clean, honest
**Words to avoid:** revolutionary, disruptive, enterprise-grade, synergies, leverage, best-in-class, innovative
**Glossary:**
| Term | Meaning |
|------|---------|
| Pageview | One load of any page |
| Session | A visit (ends after 30min inactivity) |
| Goal | A conversion event you define (signup, purchase, etc.) |
| Cookieless | No cookies placed on visitor browsers — ever |

---

## Brand Voice
**Tone:** Direct, technically confident, a little dry wit — like a senior engineer who's also a good writer
**Style:** Short sentences. No padding. Gets to the point. Respects the reader's intelligence. Occasional deadpan humor.
**Personality:** Honest, precise, calm, slightly irreverent

---

## Proof Points
**Metrics:**
- Under 1KB script (45x lighter than Google Analytics)
- Loads in <5ms
- <3% ad blocker rate (vs 40% for GA among developer audiences)
- GDPR, CCPA, PECR compliant out of the box
**Customers:** Indie Hackers community, Product Hunt launches, EU e-commerce brands (mock)
**Testimonials:**
> "I set up Stratum in 4 minutes. Spent the next hour staring at real-time visitors instead of working." — Alex M., Indie Maker
> "Finally killed our cookie banner. Conversion went up 8%." — Sara K., SaaS Founder
> "I manage 40 client sites. Stratum's multi-site dashboard saves me hours every week." — Tom R., Agency Lead
**Value themes:**
| Theme | Proof |
|-------|-------|
| Privacy by default | No cookies, no consent needed, GDPR compliant |
| Accuracy | <3% ad blocker rate; no data sampling |
| Simplicity | 1KB script, 1 line of code, real-time in minutes |

---

## Goals
**Business goal:** Grow MRR to $50k by converting indie developers from Google Analytics
**Conversion action:** Start free trial (no credit card required)
**Current metrics:** 2,400 active sites, 12% free→paid conversion, 94% annual retention (mock figures)
