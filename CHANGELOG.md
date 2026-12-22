# Changelog

Dated log of major site and content updates. Backfilled from real
commit history, not a list of every commit, but the milestones that
changed what the site says, how it's structured, or how discoverable
it is.

## 2026-12-22 (site sweep follow-up)

- Course lesson pages (`/course/*`) are sent by the server to signed-in members only. Before, the page text could be read in the source without signing in.
- `robots.txt` no longer blocks pages marked noindex, so crawlers can see the noindex. AI crawler access is unchanged.
- A report-only Content-Security-Policy header. It blocks nothing; violations go to the function log.
- The AI Readiness Score retries if an email address cannot be saved, then says so and offers "Try again".
- Organization schema no longer lists a founding date or founders. Shorter titles and descriptions on nine pages.
- Wording: "the one product we sell", "New episodes weekly" and two mentions of keywords are gone. `/framework` links the two-page overview PDF.
- 27 unused images removed, two large ones compressed.

## 2026-12-22 (site sweep)

- `/resources/` lists podcast episodes 12 to 16, newest first. `data/episodes.json` now also drives `/resources/`, its ItemList, the homepage "Latest" link, `rss.xml` and the MCP `search_knowledge_base` tool, so a new episode is one new entry in that file.
- `search_knowledge_base` finds podcast episodes, "stage gate", "boring win" and the Discord community, and falls back to matching every word when no exact phrase matches.
- Podcast schema: episodes 1 to 11 have episode numbers, the release dates of episodes 1, 2, 6 and 7 match the podcast feed, videos carry their YouTube upload time, and Spotify pages are no longer described as MP3 files. The 90-day overview video has its upload date and length.
- The two-page overview PDF is now `/ai-rollout-framework-overview.pdf`; the old address redirects (301).
- `sitemap.xml` dates are the last day each page's text changed. `tools/check-sitemap.py` (part of `npm run check`) checks that every public page is listed once.
- Phone layout: three pages no longer scroll sideways, and list items on eleven guides no longer split into narrow columns. The contact form's error message is readable, form errors are announced to screen readers, and the downloads button is styled.
- FAQ entries that compared the framework with itself after the product rename are reworded; duplicate entries in `api/framework.json` are gone.

## 2026-12-22 (signed links for paid media)

- Framework lessons, the audio masterclass and the retired Learning Path videos now play from four-hour, read-only signed links after the member check, as AI at Work already did. `js/media-resume.js` fetches a fresh link and resumes if one expires. With no session secret or storage key, nothing is served.
- Public videos moved to their own container, `arf-public`: the homepage video, the free preview lesson and the sample company welcome.
- The free preview on `/framework`, `/downloads` and `/start` is now course lesson I-1 (2:00), with captions and a matching transcript. It replaces two older videos that used a retired product name.
- `/framework`: the "order of use" picture no longer shows a retired product name, and Stage 3 says "expand, refine, or hold", as the course does.

## 2026-12-22 (homepage video)

- The homepage has a new 1:58 overview video, "The AI Rollout Framework in Two Minutes", hosted as `arf-homepage-video.mp4`. It replaces the 2:22 video, whose audio still used retired product names. Captions, transcript, schema, `index.md` and the llms files match the new narration.
- The video art is the same picture with the new running time (`images/arf-homepage-video.jpg`).

## 2026-12-22 (Release B fixes)

- `/privacy` and `/terms` are complete: no bracketed placeholders remain. The seller, data controller and copyright owner is Steve Buckner, a sole proprietor in Michigan; "AI Rollout Framework" is the product name, so `legalName` is gone from the Organization schema.
- The Custom AI at Work branding fee is refundable if cancelled before the branded version is delivered, and not after. The branded page, `api/framework.json` and `/terms` say the same.
- Visitors whose browser time zone is in Europe see a cookie banner; GA4 and Clarity load for them only after they accept, and "Cookie choices" in the footer reopens it. Both tags now load from `js/analytics.js` on every page.
- `/learning-path` and everything under it redirects (301) to `/framework`. The `robots.txt` blocks on it are gone so crawlers can see the redirect.
- The homepage video transcript and captions use the current product name; the video's audio still says the former one. Remaining old names in headings, keywords, the AI Glossary for Leaders and the audio sample's tags are replaced, and the line about working with a small number of organizations is removed.
- Page 8 of the AI Rollout Briefing Kit no longer has text running over the edge of its three boxes.

## 2026-12-21 (Release B, part 2: positioning)

- The homepage has seven parts: the hero (primary button "Start with the Free Assessment", a text link to pricing), the overview video, "Why now" (a Copilot rollout, a leadership question, a customer's AI policy question, each tied to a file in the product), how it works, "A consultant, or this?" (structure only, no outside prices), proof (David S. and Craig B. verbatim, Steve's credentials, the NIST crosswalk as alignment, the podcast, deliverable samples, the guarantee), then pricing and the FAQ.
- The "Start free" band, the credibility strip and the longer hero description moved to `/framework` (a "Start free" disclosure). `/framework` has "Who this is for, and not for." and shows four FAQ questions with the other 18 behind "More questions"; every answer stays in the page and in the FAQPage schema.
- `api/framework.json` adds `audience`, `whyNow` and `comparedToConsultant`; the MCP `get_framework_overview` tool returns them. `llms.txt`, `llms-full.txt` and the Markdown twins describe the new page order.

## 2026-12-21 (Release B, part 1: foundation)

- One product name everywhere: "AI Rollout Framework" replaces "Executive Suite" and "AI Capability Rollout Framework" (the David S. testimonial and the spoken homepage video transcript stay verbatim). The free kit is the "AI Rollout Briefing Kit"; the old PDF address 301s to the new one.
- The ten framework templates are the edited copies. The "AI Pilot Approval Two-Pager" is the "Pilot Approval Brief" (key `fw-pilot-approval-brief`). Decision words: Proceed, Proceed with conditions or Not yet before the pilot; Expand, Refine or Hold after it.
- Old numbered course-video keys and the old `#lesson-N` anchor map are gone. `/podcast.xml`, the beginner PDFs in `/course-files/` and the two course-outline PDFs carrying old branding now return 404. The podcast feed is the Anchor feed.
- New `/privacy` and `/terms` pages (drafts with bracketed placeholders), linked from the footer, checkout and every form.
- The NIST AI RMF article has a sourced crosswalk of what the framework contains (alignment, not endorsement) and the December 2026 SI RMF draft note. Unsourced figures on the adoption-curve page, the "30% rule" answer and the homepage hero line are reworded.
- Episodes 12 to 16 are built from `data/episodes.json` by `tools/build-episodes.py` (pages, schema, sitemap, llms files, podcast index and `/api/podcast-episodes.json`). Episodes 14, 15 and 16 are new.
- Health: heading levels, document titles inside public and member files, llms dates, an unclosed style block on the Episode 13 page.

## 2026-12-21 (Release A: video cutover and lesson restructure)

- The course uses the 22 re-recorded videos in the `course-v2/` folder of the media container: 21 lessons (Introduction 3, Stage 1 seven, Stage 2 five, Stage 3 six) and a dated AI landscape update on the course home (reviewed December 2026, next review March 2027). `/api/course-video` has a key per video (`I-1` to `L-1`); every old key (`welcome`, `01` to `36`) still works.
- Four lessons were merged into others: "The AI Capability Gap" into the introduction's "Why structure beats speed, and the capability gap", the Stage 1 recap into the Stage 1 check-in, "Identifying Safe Pilot Opportunities" into Stage 2 lesson 1, and the Stage 3 recap into "What you have built". New: "Find the AI already in use" and "When AI can act, and AI security" in Stage 1. The S3-5 video sits in "Beyond Day 90", which now comes between the scaling lesson and the closing lesson, the order the videos lead into each other.
- Every lesson video has a poster, English captions (off by default; the CC choice is remembered) and a transcript, both served members-only through `/api/member-file`. The four "Note" banners about the old videos are gone. Each course page says the lessons are narrated with an AI voice, and each video shows its runtime.
- Lessons have stable ids (the video id, or a slug for a text lesson). Course progress moves to new storage keys, so earlier ticks are cleared once with the notice "The course was updated. Your progress has been reset." Old `#lesson-N` links land on the lesson that now holds that content.

## 2026-12-17 (Release 5: Custom AI at Work is seats plus branding)

- Custom AI at Work is now AI at Work seats ($9.99 each, $89.91 per 10-pack) plus branding at $299 once: your logo, company information and an intro in your words, in front of the 49-minute course.
- A policy, welcome video, prompt packs or custom modules are custom work, scoped and quoted on a free 30-minute call. They are not part of the standard price.
- The instant quote has two questions (seats, branding yes or no); the total is the sum of its rows.
- The Custom AI at Work card has a new headline, bullets and price line, and a quieter outline button so gold stays on the buy buttons. Its width matches the pricing card above it.
- API JSON, llms files, FAQ schema, the QA dataset and the pricing doc match the new offer.

## 2026-12-16 (Release 4: ship-shape pass)

- The stale "Do I need to upgrade?" question is gone from `/framework`, its FAQPage schema, its Markdown twin, `llms-full.txt` and `docs/qa-dataset.json` (22 questions remain).
- `/free` and `/free/` redirect (301) to the free assessment at `/ai-readiness-score`.
- One Custom AI at Work card (setup from $995, plus $9.99 per seat, with an instant quote and a free 30-minute call) sits under the Executive Suite card on the home page, under the seat pricing on `/employee-training` and before the FAQ on `/framework`. A slim one-line version is on `/resources/` and in the shared footer.
- `/company-branded-ai-training` shows an illustrative branded welcome screen and, on phones, a sticky "Get my instant quote" bar that hides while the quote is on screen.
- Seat checkout on `/enroll` is seats only. Branding ($299 once) is part of Custom AI at Work and billed with its setup; a quiet line under the seat total links there. The branding price, its Stripe price and the server-side handling are unchanged.
- The course area (`/course/*`) uses the public navy and gold design: a progress hero ("N of 6 sections complete"), a vertical timeline with the two leadership gates, glow video frames, Mark complete and previous / next lesson links, and a grouped, searchable tools library with file-type icons. Progress is kept in the browser only and does not sync across devices. Lesson content, video sources, downloads and gating are unchanged.

## 2026-12-15 (Release 3: one page per product, one header)

- `/framework` is the Executive Suite page. It merges the former `/executive` page, opens with one "Get the Executive Suite" button that goes straight to checkout, and folds the kit details and the 13 tools into rows you open. `/executive`, `/executive/`, `/executive.html` and `/executive.md` redirect to it in one hop.
- The home hero's primary button goes straight to checkout; the free assessment is a text link beside it. The home pricing card has one button and two links beneath.
- One header on every public page (Executive Suite, AI at Work, Resources, About, Sign in, and a "Get the Executive Suite" button) and one nine-link footer in three columns (Products, Free, Company). `npm run check` now fails if a page drifts from it (`tools/check-header.py`).
- One product page per offer: the separate upgrade path is gone from page copy, checkout and the pricing doc.
- AI at Work shows its price right after the hero, and its overlapping sections are merged. Custom AI at Work shows "Setup starts at $995" in the hero, puts the instant quote right after it, and books the free call through Cal.com.
- "Sign in" replaces "Member login"; the thank-you page is titled "Payment confirmed"; the contact form drops its topic menu; the refund answers name Custom AI at Work.
- The MCP server is version 1.2.1: `get_pricing` links the Executive Suite at `/framework`.

## 2026-12-15 (Release 2: one offer, three prices)

- Pricing is three prices: the Executive Suite at $249.99 (the full framework course, the Suite and one AI at Work seat), AI at Work seats at $9.99, and a 10-pack at $89.91 (pay for 9, get 10). The framework-only option, the previous Suite price, the Rollout Pack, the three seat tiers and the paid co-branding add-on are retired. Branding is $299 once at any company size.
- All custom work has one name, Custom AI at Work. `/company-branded-ai-training` gives an instant quote from three inputs (seats, branding, custom modules) with a free 30-minute call booked beside it; the inquiry form is gone.
- The paid Rollout Strategy Session is off every public page and the members area. The free 30-minute call is the only one-to-one option.
- One primary button per public page, one name per thing ("Executive Suite", "AI at Work", "Custom AI at Work"), and "in IT since 1986" with no year counts. The `/framework` video that mentioned the former brand, with its schema, is removed.
- The contact and readiness-score forms are registered with Netlify Forms again, so their submissions arrive.
- New for every framework buyer: the AI Capability Playbook (months 4 to 24), the AI Champions & Team Routines Kit (the champions guide merged with weekly and monthly routine cards), and the AI Adoption Scorecard with new Habits and Backlog sheets. Four course lessons carry a short note where the video and the current tools differ.
- The MCP server is version 1.2.0: `get_pricing` and `get_seat_quote` follow the new prices, and `get_seat_quote` takes `branding` (the old `coBranding` name still works).

## 2026-12-14 (one connected framework in the members area)

- The members area shows the framework on one page: one 90-day cycle with two leadership gates, and three horizons (Launch, days 1–90; Advance, months 4–12; Sustain, year two onward). The Executive Suite section is arranged by horizon and job instead of by file type, with four entry points by maturity, an "I need to…" jump list, and a "use it when" line and length on every file. The Rollout Strategy Session is described as a quarterly capability review (same price and checkout).
- The course links each lesson to the Executive Suite files that go with it (shown only to Suite members; framework-only members see a one-line pointer), and Stage 3 gains a text lesson, "Beyond Day 90". The tools page maps the course's short pillar names to the four public pillar names.
- `/framework` lists the real tools in each of the four modules, replacing twelve descriptive names that did not match a file. Two policy articles no longer say the framework includes a policy starter template; the policy templates are in the Executive Suite.
- The public course outline PDF no longer mentions a mid-point check-in call.
- The Leading Our AI Rollout deck uses the framework's stage names (slide 6) and maps the data traffic light to the four data classes, with Red allowed only in tools the policy approves (slide 7).

## 2026-12-05 (company version of AI at Work)

- New page `/company-branded-ai-training`: AI at Work built around one company's rules (logo, a welcome video on its AI acceptable use policy and approved tools, its policy file, prompt packs for three departments). Starts at $995 setup, plus seats. It replaces "full customization is quoted after a short conversation" everywhere. Inquiries use a new Netlify form, `company-training-inquiry`.
- Company-version orders have their own refund terms, stated beside the guarantee: the setup fee is fully refundable until the client approves the script and non-refundable after; seats are refundable in full within 30 days of delivery.
- Enrolled employees of a company-version client see its materials on `/ai-at-work/`, served by `/api/ai-at-work-company`. Nothing records whether they were opened.
- The MCP server is version 1.1.6: `get_seat_quote` lists the company version among its alternatives. Tool names and schemas are unchanged.

## 2026-11-14 (Phase 2: previews, next steps, use cases)

- `/executive` shows samples instead of repeated contents lists: one Board Briefing Pack slide, a redacted first page of the AI Acceptable Use Policy template, the ROI & Impact Calculator's projection with its pre-filled example values, and the AI Adoption Scorecard with sample figures. The nine Rollout & Operations Kit templates are a compact list instead of nine cards. A "first 48 hours" line sits under the headline: the course introduction, the AI Readiness Score as a baseline, and the included 49-minute AI at Work seat.
- The AI Readiness Score result shows one recommended next step for each stage, with one button, before any email is asked for: the framework for Early Exploration, the Executive Suite for Developing Capability and Operational Readiness. The primary-gap analysis and both PDF reports still unlock with an email.
- `/framework` answers "What is AI change management?" (in place of "The Real Problem", keeping its four gaps) and adds AI use cases by department: the recommended first pilot, and one use to avoid as a first pilot, from each of the five Executive Suite roadmaps (Sales, Operations, HR, Marketing, IT). "What You Walk Away With" is folded into the 90-day path. Two new FAQs replace two that repeated other answers on the page.
- The members area opens the Executive Suite with a "Start here" card for the first 48 hours.
- The MCP server is version 1.1.4: `assess_ai_readiness` returns the new, more specific stage recommendations. Tool names, descriptions and schemas are unchanged.
- The masterclass sample's AudioObject name is "Executive Audio Masterclass: Sample".

## 2026-11-14 (later the same day)

- Em dashes removed site-wide: pages, JSON-LD, Markdown variants, llms files, API JSON, the Q&A dataset, the KB docs and the brochure PDF. Each was replaced by context (comma, colon, period, parentheses, or a hyphen for empty-field placeholders); numeric ranges use en dashes. Podcast episode and video titles that match YouTube and Spotify are unchanged.
- `/enroll` heading reads "AI Capability Rollout Framework + Executive Suite", its guarantee box uses the same sentence as the rest of the site, and the Executive Suite list includes both members-only Discord channels.
- The MCP server is version 1.1.3: readiness recommendations and knowledge-base text no longer contain em dashes. Tool names, descriptions, schemas and behavior are unchanged.

## 2026-11-14

- One guarantee sentence for every product and beside every buy button: "30-day money-back guarantee: email info@airolloutframework.com within 30 days for a full refund." The earlier condition ("if you work through the framework") is gone. `api/framework.json` keeps `guarantee` as the short name and adds `guaranteeTerms` with the full sentence.
- The Rollout Pack ($899) is for new buyers only and is described once, on `/employee-training`; it no longer appears on `/executive`. `api/framework.json` adds `rolloutPack.eligibility`.
- AI at Work pricing reads "$39 per seat, dropping to $19 at 50+"; co-branding is $249 below 50 seats and free at 50+.
- `/contact` answers group pricing with the AI at Work seat tiers and the Executive Suite (the old "$99 per seat" answer is gone).
- `/executive` has one contents list (`#whats-included`), which now states that Suite buyers get both members-only Discord channels; the homepage and `/framework` link to it. Two overlaps are explained: the vendor assessment checklist vs the Vendor AI Risk Questionnaire, and the Board Briefing Pack vs the Leading Our AI Rollout deck.
- Steve's background reads "40 years in IT since 1986" everywhere, and `/about` links the public Microsoft Learn transcript.
- Answer-first headings: "What is shadow AI, and why is it a problem?", "AI policy example", "Copilot readiness assessment".
- GA4 funnel events: `assessment_start`, `assessment_complete`, `generate_lead`, `briefing_kit_download`, `view_item` (Executive Suite), `enroll_click`, `begin_checkout`, `purchase` (value read from `api/framework.json`). The 404 page now carries GA4 and Clarity.
- The MCP server is version 1.1.2: its pricing and FAQ data carry the new guarantee and Rollout Pack wording. Tool names, descriptions, schemas and behavior are unchanged.

## 2026-11-11

- Homepage: one primary call to action (the free AI Readiness Assessment) is now visible without scrolling on common laptop and phone screens. The page is shorter, and nothing was removed from the site: the problem cards, four pillars, stage diagram, 13-tools list and the 2:49 Lesson 1 preview now live in full on `/framework`, and all nine homepage FAQs remain in the page and its FAQPage schema.
- The free kit is named the AI Capability Briefing Kit everywhere (it was also called the "AI Readiness Starter Kit" on some pages), and every link to it goes to the signup on `/downloads`.
- `/ai-implementation-roadmap` answers "What is an AI implementation strategy?", how an AI implementation strategy, plan and roadmap differ, and how to build an AI rollout strategy. The operations readiness guide is retitled "How Operations Teams Measure AI Readiness".
- The MCP server is version 1.1.1. `initialize` now returns `instructions` (public content, which tools are read-only, and that `email_me_the_kit` is the only tool that writes and needs the user's consent). Tool descriptions open with "Call this when …" and say what each tool returns; tool names, input schemas and behavior are unchanged. Browser-based clients can send the `MCP-Protocol-Version` header (CORS).
- `docs/qa-dataset.json` rebuilt from every live FAQPage: 211 questions.
- `docs/visibility-question-set.md` added: the eight questions used each month to check whether AI answer engines name or cite the framework.

## 2026-10-08

- The `email_me_the_kit` success example in `docs/mcp-capabilities.md` (1.1.0) was captured from production.
- The MCP server is version 1.1.0 and now has nine tools. New: `get_starter_kit` (describes the free Briefing Kit), `get_seat_quote` (AI at Work seat pricing, read from `api/framework.json`, with co-branding and a cheaper-tier hint) and `email_me_the_kit` (emails the Briefing Kit to an address the user supplies; requires explicit consent and is rate limited). All tools now carry annotations and titles, descriptions say when to use each tool and what it does not do, links to site pages carry `ref=mcp`, and `assess_ai_readiness` adds a `fullAssessment` link to the free assessment. Tool use is counted per day by tool name only.
- Social sharing: a default 1200×630 share image (`/images/og-default.jpg`) is now set as og:image and twitter:image on 38 indexable pages, and og:site_name is "AI Rollout Framework" on every page.
- Hardening: Stripe webhook grants access only for paid sessions (and handles delayed-payment events), baseline security headers added site-wide, muted-text contrast raised to WCAG AA.

## 2026-10-07

- New resource page explains EU AI Act Article 4 (AI literacy) and what records to keep; general information, not legal advice.
- New resource page maps the NIST AI RMF's four functions to the 90-day system; FAQs now say "Controlled Pilot" to match /framework.
- AI at Work page now states acceptable-use training, seat page and certificate ID; schema disambiguation added.
- Markdown variants are now generated: `tools/build-md.py` renders each
  page's visible <main> as Markdown (frontmatter, full-URL links, every FAQ
  question and answer) and `--check` reports drift. All 39 .md files were
  regenerated; every indexable page now advertises its .md with a
  `<link rel="alternate" type="text/markdown">` in the head. `npm run check`
  runs the generator check with the other verify scripts. The framework
  page's empty "course outline" box (no button) was removed; the AI at
  Work page shows a worked seat-price example; the homepage transcript
  links its caption and transcript files.
- Paid Framework deliverables are now served only to signed-in members.

## 2026-10-06

- Homepage: a new 2:22 overview video, "The AI Rollout Framework in Two
  Minutes", now sits in the hero under the buttons (Azure `airollout-media`,
  captions off by default with a CC toggle, full transcript on the page,
  its own VideoObject). Directly under it, a two-card "Your next step"
  strip: the free AI Readiness Assessment, then the Executive Suite. The
  three Start-here cards are gone from the hero, and the 2:49 Lesson 1
  preview moved, unchanged, into the framework section.
- The captions toggle is now one shared helper in `js/site.js` (styles in
  `css/site.css`), used by the homepage and the AI at Work player, with the
  same remembered choice across the site.
- AI at Work seat tiers moved to $39 for 1 to 14 seats, $29 for 15 to 49
  and $19 for 50 or more, still applied to the whole order (1 to 500
  seats per order). Co-branding ($249 once) is now free from 50 seats.
  The seat prices themselves are unchanged.
- Every Executive Suite now includes one AI at Work seat, assigned to the
  buyer, for new purchases, the $200 upgrade and the Rollout Pack.
  Existing Suite owners receive it too. Later seat purchases by the same
  email add to the same organization and keep the same enrollment link.
- The Rollout Pack ($899) is now described as the upgrade path for
  Executive Suite buyers: the Suite plus 25 additional seats, 26 in all
  including the seat the Suite already includes ($600 more than the
  Suite; saves $125 versus buying separately).
- Two new Executive Suite files: the AI Glossary for Leaders (20-page
  PDF, ten topic areas, A to Z index) and Leading Our AI Rollout (15
  editable PowerPoint slides with speaker notes).
- The community moved to Discord. `/community/` is now its landing page;
  the earlier on-site discussion forum was retired and its URLs redirect
  there. The $99 framework now lists access to the members-only AI
  Rollout Framework channel; Executive Suite owners get both
  members-only channels.
- The MCP server is version 1.0.2: `get_framework_overview` now carries
  the community and the full Executive Suite contents, and tool
  descriptions read their prices from `api/framework.json`.

## 2026-10-04

- Launched [AI at Work: Essentials for Every Employee](https://airolloutframework.com/employee-training),
  a 49-minute AI training course for every employee: seven modules, 10
  downloads, a 12-question quiz, a completion certificate, two
  interactive tools (Prompt Builder and Time Savings Tracker), and
  optional captions and transcripts. Seats are $39 (1 to 24), $29 (25
  to 99) or $19 (100 or more), with the tier rate applied to the whole
  order; co-branding is $249 once, free at 100+ seats; the Rollout Pack
  (Executive Suite plus 25 seats) is $899. 30-day money-back guarantee.
  Module 1, its transcript and its worksheet are free with no email
  gate.
- Buyers get a seat page (enrollment link, allowed email domains,
  employee progress and CSV export); employees get progress tracking,
  a server-graded quiz and a downloadable certificate. Course videos
  stream from a private container through short-lived signed links.
- Retired The Complete AI Learning Path. Its checkout link now
  redirects to `/employee-training`; the "Team
  Training" nav item is now "AI at Work". `api/framework.json`,
  `api/faq.json`, `llms.txt`, `llms-full.txt`, the docs and the MCP
  server (`get_pricing`, plus a new public `get_ai_at_work_course`
  tool) carry the new course.

## 2026-09-30

- Made the Framework + Executive Suite bundle the lead offer at $299
  (upgrade for framework buyers: $200); the AI Capability Rollout
  Framework on its own stays available at $99 as the lighter option.
  The 30-day guarantee is unchanged. `/enroll` now defaults to the
  Suite with a "Framework only" switch, the home page, `/framework`,
  `/executive`, `/ai-readiness-score` and the sample results page lead
  with the Suite, and every page gains an "Executive Suite" nav item.
  `api/framework.json`, `llms.txt`, `llms-full.txt`, the FAQ, the docs
  and the MCP server's `get_pricing` (now with a `recommendedOffer`
  field) carry the new order and prices.
- Published a two-page
  [Executive Suite overview brochure](https://airolloutframework.com/executive-suite-overview.pdf),
  generated from `api/framework.json` so its prices and contents can't
  drift from the site.

- Published two answer-first governance guides that link to the new
  kit:
  [Why Your Organization Should Use Business or Enterprise AI Plans](https://airolloutframework.com/resources/business-enterprise-ai-plans/)
  (consumer vs. business vs. enterprise plans, with a ChatGPT / Claude /
  Microsoft Copilot / Gemini comparison verified against vendor
  documentation) and
  [Microsoft Copilot Readiness: Fix Oversharing Before You Turn It On](https://airolloutframework.com/resources/microsoft-copilot-readiness/)
  (find, contain, fix and keep-clean steps with Microsoft Purview and
  SharePoint Advanced Management; Restricted SharePoint Search
  retirement). Seven FAQ pairs each with FAQPage schema, Markdown twins,
  and entries in `llms.txt`, `llms-full.txt`, `sitemap.xml`, `rss.xml`,
  the resources hub and [qa-dataset.json](qa-dataset.json).
- Added the Rollout & Operations Kit to the Executive Suite: nine gated
  templates for running an AI rollout day to day: AI Data
  Classification Guide, Enterprise AI Tier Guide, Shadow AI Inventory
  Worksheet, AI Policy Rollout Kit, AI Incident Response Playbook,
  Microsoft Copilot Readiness Guide, Vendor AI Risk Questionnaire, AI
  Champions Program Guide and AI Adoption Scorecard (eight Word
  templates and an Excel spreadsheet). They reuse the AI Governance &
  Policy Kit's data classes, tool tiers and risk ratings. Vendor and
  Microsoft details are stamped "Verified as of 30 September 2026".
- Prices unchanged ($199 bundle, $100 upgrade). Existing Executive
  Suite owners receive the kit at no extra cost.
- Updated the offer description in
  [pricing-and-tiers.md](pricing-and-tiers.md), `api/framework.json`
  (and so the MCP `get_pricing` and `get_framework_overview` output),
  `api/faq.json`, [faq-troubleshooting.md](faq-troubleshooting.md), the
  `/executive` page (new Rollout & Operations Kit section, Product
  schema, FAQ), checkout, the framework and home page cards, `llms.txt`
  and `llms-full.txt`. The files themselves are served only to signed-in
  Executive Suite members.

## 2026-09-29

- Published [Why Do Most AI Pilots Stall?](https://airolloutframework.com/why-ai-pilots-stall),
  the companion article for AI Rollout Podcast Season 3, Episode 11 and
  the first episode in the citation-first format (question-titled
  chapters, answer-first). The page carries the episode itself: YouTube
  player with chapter links, Spotify link, full transcript, and
  `PodcastEpisode` + `VideoObject` schema with one `Clip` per chapter.
  Ten FAQ pairs, a one-page AI pilot charter, and cross-links to and
  from the pilot program guide, the pilot scaling guide, the AI adoption
  framework and the AI implementation roadmap.
- Added "AI pilot charter" and "AI pilot purgatory" to
  [entity-definitions.md](entity-definitions.md) and to the MCP
  `search_knowledge_base` index.
- Added the pilot charter and the pre-mortem to Phase 2 in
  [framework-methodology.md](framework-methodology.md).

## 2026-09-25

- Released the Executive Audio Masterclass (59 minutes, 11 chaptered
  segments) as a gated Executive Suite download: M4A with chapter markers
  plus an MP3 fallback, served from Blob storage after the members
  session check. Sales copy, `api/framework.json`, `api/faq.json`,
  `llms.txt` and `llms-full.txt` now describe it as included rather than
  upcoming.

## 2026-09-23

- Added the Executive Suite: a $199 Framework + Executive Suite bundle
  and a $100 upgrade for existing framework owners, with a new
  `/executive` page (FAQPage schema written around the AI policy
  template searches that DataForSEO showed real, low-difficulty demand
  for). Pricing added to `api/framework.json`, `api/faq.json`, the MCP
  `get_pricing` tool, `llms.txt` and `llms-full.txt`.
- Paid Executive Suite files are served by a session-checked function
  from outside the public site, not from `/course-files/`.

## 2026-09-14 (later)

- Published three long-tail resource pages, each chosen from DataForSEO
  difficulty and volume rather than guesswork: `/resources/ai-adoption-challenges/`
  (KD 5), `/resources/ai-adoption-curve/` (KD 17), and
  `/resources/ai-adoption-strategy/` (KD 24).
- The strategy page states the strategy/framework/roadmap distinction
  explicitly, because `/ai-adoption-framework` and `/ai-implementation-roadmap`
  already hold the neighbouring terms and the three would otherwise compete
  for the same queries.
- `/resources/ai-rollout-framework-guide/` already carried a "Common AI
  adoption challenges" section, so it now defers to the dedicated page rather
  than splitting the phrase between two URLs.

## 2026-09-14

- Added the public Microsoft Learn transcript as verifiable evidence for
  the Microsoft certifications: `learn.microsoft.com/users/azuresteven` in
  Steve Buckner's Person `sameAs`, `recognizedBy` (issuer) on every
  credential, and a transcript `url` on the Microsoft ones. Named-but-
  unlinked credentials are claims; a resolvable transcript is evidence.
- Wired up IndexNow (key file at the site root plus `tools/indexnow.mjs`)
  so a changed page reaches Bing in minutes rather than on crawl schedule.
- Fixed `MAILERLITE_GROUP_TEAM_TRAINING_PURCHASED`, which was missing a
  leading digit: team-training purchasers were never being tagged.
- Forwarded the branded-training interest form to MailerLite; it was the
  one capture point still posting only to Netlify Forms.

## 2026-08-20

- Built `/ai-implementation-roadmap`: a new page targeting "AI
  implementation roadmap," with the real 90-day/three-phase structure,
  Article + HowTo + FAQPage schema, and reciprocal internal linking
  with `/ai-readiness-score`.
- Added YouTube (`@AIRolloutFramework`) as the 10th entry in the
  Organization `sameAs` array, identical across all pages carrying
  Organization schema.
- Renamed the GitHub account to `airolloutframework`; updated the
  local git remote and repo references.
- Populated the Organization `sameAs` array with 9 external entity
  profiles (Product Hunt, Crunchbase, LinkedIn company page, Indie
  Hackers, Spotify, Apple Podcasts, AlternativeTo, SaaSHub, GitHub) and
  added Steve Buckner's personal LinkedIn to his Person schema node.

## 2026-08-19

- Deepened `/ai-readiness-score` for AI-Overview citation: added a
  "built for mid-market teams, not enterprise IT" section, a readiness-
  vs-maturity-model distinction, and 3 new FAQ entries sourced from
  live "People Also Ask" data.
- Scrubbed a legacy brand reference from the podcast RSS
  feed (52 episodes): remapped stale links, fixed a malformed anchor,
  removed invisible characters.
- Sitewide title-length pass: tightened 15 pages from 75–124 characters
  down to 39–50, then a follow-up pass brought the remaining 6
  borderline pages under 60 characters: every indexable page on the
  site is now under the 60-character SERP display limit.
- Refreshed `sitemap.xml` `lastmod` values to real per-page dates.
- Added a standalone-training disclosure to the $24.99 course area,
  clarifying that the four Learning Path courses do not tie into the
  90-day framework.

## 2026-08-18

- Framework free preview switched to the real welcome video (01.mp4);
  reduced checkout friction by moving the Learning Path preview to the
  marketing site.

## 2026-08-17

- Learning Path course area completed: all four courses (Using AI
  Confidently, AI Made Simple, AI Skills Accelerator, AI for Business)
  plus Additional Resources.
- Fixed a Stripe webhook bug mislabeling coupon/Payment-Link purchases
  as the framework product; made the post-purchase `/thank-you` page
  product-specific.

## 2026-08-16

- Course delivery infrastructure built: signed members-area sessions,
  gated video delivery, and supporting tools.

## 2026-08-15

- Fixed AI Readiness Score report downloads to generate personalized
  PDFs client-side.

## Earlier

- Initial site build: on-domain Stripe checkout, a members area, a
  free preview flow, and the SEO/AEO layer (schema, `llms.txt`,
  `robots.txt`, markdown-per-page) in place from launch.
