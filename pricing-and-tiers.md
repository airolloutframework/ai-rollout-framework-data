# Pricing & Tiers

> **High drift risk.** Pricing is the fastest-changing fact on this
> site. `api/framework.json` is the source of truth (the MCP server's
> `get_pricing` tool reads it directly); this file mirrors it, and
> `tools/check-price-drift.mjs` checks the pages against it.
> On 2026-12-15 (Release 2) pricing was simplified to three prices: the
> Executive Suite at $249.99, AI at Work seats at $9.99 and a 10-pack at
> $89.91. The framework-only option, the previous Suite price, the
> Rollout Pack, the three seat tiers, co-branding (and free co-branding at
> 50+ seats) and the paid Rollout Strategy Session were retired. All
> custom work is now one product, Custom AI at Work, priced by an instant
> quote. Earlier history is in `CHANGELOG.md`.
> **Include this file in any future pricing-consistency audit sweep**,
> alongside the HTML pages and `api/framework.json`.

## The three prices

| Product | Price |
|---|---|
| Executive Suite | $249.99 one-time |
| AI at Work seat | $9.99 each |
| AI at Work 10-pack | $89.91 (pay for 9, get 10) |

Branding ($299 once) and Custom AI at Work (quoted) are options, not
products in their own right.

## Executive Suite
The one core product: the full AI Capability Rollout Framework course,
plus the board-level layer for leaders who need to present AI adoption
upward.

| | |
|---|---|
| **Price** | $249.99 USD |
| **Billing** | One-time payment |
| **Access** | Lifetime: the full framework course and tools, the Executive Suite, and future Executive Suite additions |
| **Includes** | One AI at Work seat for the buyer, assigned automatically |
| **Guarantee** | 30-day money-back guarantee: email info@airolloutframework.com within 30 days for a full refund |
| **Checkout** | [airolloutframework.com/enroll](https://airolloutframework.com/enroll) (the default) or `/enroll?product=executive` |
| **Landing page** | [airolloutframework.com/framework](https://airolloutframework.com/framework) |
| **Free entry point** | [AI Readiness Score](https://airolloutframework.com/ai-readiness-score) (free, 3–5 min) |

Includes the full 90-day framework course and its 13 tools, plus: the
Board Briefing Pack (editable PowerPoint), the AI ROI & Impact
Calculator, the AI Governance & Policy Kit (three editable Word
templates, not legal advice), 90-day execution roadmaps for Sales,
Operations, HR, Marketing and IT, the Executive Audio Masterclass (59
minutes of audio), the AI Glossary for Leaders (20-page PDF), Leading
Our AI Rollout (15 editable PowerPoint slides with speaker notes), one
AI at Work seat for the buyer, both members-only channels in the
Discord community, and the Rollout & Operations Kit: nine templates for
running the rollout day to day

1. **AI Data Classification Guide**: Twelve everyday examples showing
   employees which information can go into which AI tool.
2. **Enterprise AI Tier Guide**: Why company data belongs on business
   and enterprise AI plans, with a platform comparison worksheet and a
   setup checklist.
3. **Shadow AI Inventory Worksheet**: An employee survey, an IT
   discovery checklist and a register for finding the AI tools already
   in use.
4. **AI Policy Rollout Kit**: An announcement email, manager talking
   points, an employee FAQ, a one-page quick reference, an
   acknowledgement log and a refresher schedule.
5. **AI Incident Response Playbook**: First-hour steps, severity
   ratings and containment for five common AI incidents.
6. **Microsoft Copilot Readiness Guide**: A checklist for fixing
   oversharing before you turn on Microsoft Copilot.
7. **Vendor AI Risk Questionnaire**: A short questionnaire for software
   vendors that are adding AI features.
8. **AI Champions & Team Routines Kit**: How to choose and run a network
   of department AI champions, plus one-page routine cards for managers
   (the weekly AI minute, the monthly practice session, the experiment
   card, the team working agreement).
9. **AI Adoption Scorecard**: A spreadsheet tracking licensed and
   active users, policy acknowledgement, training, incidents and
   sentiment, team habits each quarter and a running backlog of AI ideas
   by level, with a check against your ROI assumptions.

Plus the **AI Capability Playbook** (Word, 5 pages): months 4 to 24
after the first 90-day cycle. Since Release 2 the Playbook, the Champions
& Team Routines Kit and the Scorecard go to every framework buyer,
including legacy framework-only owners.

Everywhere except `/framework` and this file, the nine are listed as one
item: "Rollout & Operations Kit (nine templates for running the
rollout)", with the topic list in `api/framework.json`.

### Framework-only owners (legacy)

Buyers of the retired framework-only product now have the full
Executive Suite at no cost: `productsOf()` in `netlify/lib/members.mjs`
adds `executive` to any record that holds `framework`. The members-only
upgrade was retired in release 3 (2026-12) and is no longer sold; the
webhook still maps its price so a late-completing paid session grants
access.

## AI at Work
A 49-minute AI training course for every employee: seven modules, 10 PDF
downloads, 2 interactive tools (Prompt Builder and Time Savings
Tracker), a 12-question quiz (pass mark 75%, unlimited retakes), a
completion certificate, and optional captions and transcripts.

| | |
|---|---|
| **Seat** | $9.99 |
| **10-pack** | $89.91 (10 seats, pay for 9) |
| **Order mix** | Orders fill with 10-packs first, then single seats. If the leftover singles would cost at least as much as a 10-pack (9 seats), they become one more 10-pack, so 9 seats cost $89.91 and the buyer gets 10 |
| **Examples** | 1 seat = $9.99; 9 seats = $89.91 (10 seats); 25 seats = $229.77; 50 seats = $449.55 |
| **Branding** | $299 once, the same at any company size: logo, company information and an intro in your words. A checkbox at checkout |
| **Billing** | One-time payment |
| **Order size** | No minimum; 1 to 500 seats per order |
| **Guarantee** | 30-day money-back guarantee: email info@airolloutframework.com within 30 days for a full refund |
| **Checkout** | [airolloutframework.com/enroll?product=ai-at-work](https://airolloutframework.com/enroll?product=ai-at-work) |
| **Landing page** | [airolloutframework.com/employee-training](https://airolloutframework.com/employee-training) |
| **Free entry point** | Module 1 video, its transcript and the My AI Goals Worksheet, open with no email gate |

The buyer manages seats on a seat page (enrollment link, allowed email
domains, employee progress). Buying seats does not use one: a buyer who
wants to take the course claims a seat on the seat page. The exception
is the seat included with the Executive Suite, which is assigned to the
buyer automatically and counts as used.

### Custom AI at Work

The one name for all custom work.
[airolloutframework.com/company-branded-ai-training](https://airolloutframework.com/company-branded-ai-training)
(the URL is kept for its search equity).

| | |
|---|---|
| **Quote formula** | $995 setup + $299 if branding is wanted + $2,495 for the first custom module and $1,995 for each one after it (up to 3) + seats at $9.99 each or $89.91 per 10-pack |
| **Inputs on the page** | Seats, branding yes or no, custom modules (0 to 3) |
| **Setup covers** | One AI policy, one welcome video of about three minutes, three department prompt packs, one revision. Anything more is quoted |
| **Human contact** | A free 30-minute call, booked beside the quote. No other contact option on the page |
| **Turnaround** | Script within two business days of completed intake; no fixed time for the finished package |
| **Refunds** | Setup fee and custom modules fully refundable until the client approves the script, non-refundable after. Seats refundable in full within 30 days of delivery |
| **Changes after delivery** | Quoted |

Example: 25 seats, branding, one custom module = $995 + $299 + $2,495 +
$229.77 = $4,018.77 in all.

## Checkout mechanics (for reference, not pricing)

Checkout runs on-domain via Stripe, embedded on `/enroll`. The product
is selected by a `product` query parameter: `/enroll` (or any unknown or
retired product) sells the Executive Suite; `/enroll?product=ai-at-work`
sells seats (the buyer picks the seat count and branding on our page;
the server re-derives the 10-packs and single seats and sends Stripe
fixed line items). `/enroll?product=team-training` (the retired
Learning Path bundle) redirects to `/employee-training`. If the embedded
Stripe session fails to initialize, a hosted-checkout fallback is used
automatically: both paths route through `airolloutframework.com`, never
a third-party domain.

Stripe price environment variables: `STRIPE_EXECUTIVE_PRICE_ID`
($249.99), `STRIPE_AI_AT_WORK_SEAT_PRICE_ID` ($9.99),
`STRIPE_AI_AT_WORK_10PACK_PRICE_ID` ($89.91),
`STRIPE_AI_AT_WORK_BRANDING_PRICE_ID` ($299). The webhook still maps the
retired tier, pack and co-branding price IDs so older orders resolve.

## Verification checklist for future audits

- [ ] `node tools/check-price-drift.mjs` passes
- [ ] `$249.99`, `$9.99`, `$89.91`, `$299` branding and `$995` setup
      match across: `api/framework.json`, `api/faq.json`,
      `framework.html`, `executive.html`, `employee-training.html`,
      `company-branded-ai-training.html`, `index.html`, `llms.txt`,
      `llms-full.txt`, and the MCP `get_pricing` output
- [ ] `/enroll`, `/enroll?product=ai-at-work` and
      `/enroll?product=executive` resolve and route to the correct
      product; `/enroll?product=team-training` redirects to
      `/employee-training`
- [ ] No stray reference to a third-party checkout domain
- [ ] **Yearly (manual):** `priceValidUntil` on the Offers
      (`executive.html`, `framework.html`, `index.html`,
      `employee-training.html`) is 2027-12-31. Push it out a year before
      it lapses: an expired date can suppress Google's price snippet.
