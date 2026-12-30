# NoLifafa

**No lifafa. One hamper, from the squad.**

NoLifafa is a wedding-gifting product for friend groups in India: instead of ten cash envelopes, the squad picks individual gifts or builds a custom gift hamper of 2–3 picks for the couple, delivered before the wedding. Paying solo is the default; pooling the budget with the squad is a choice, not a requirement.

If the gifting wedge works, **ShaadiScene** becomes the parent platform brand for the wider wedding-organising layer — live photo sharing, event updates, room allocation and other Excel-and-WhatsApp tasks, and Discord-style sub-group discussions — with NoLifafa as its gifting product. The long-term idea is to capture more problems from a marriage event, one wedding at a time.

- Status: idea validation / first-revenue experiment (started 30 Dec 2026)
- Hosting plan: GitHub Pages (this repo), no custom domain until the wedge proves out
- Domains `nolifafa.com` / `shaadiscene.com` were available when checked on 30 Dec 2026; not purchased, by choice
- Instagram handles not yet verified/claimed

## The problem

Wedding guests in India default to cash in an envelope (the lifafa) because choosing a gift is risky: duplicates, looking cheap, not knowing the couple's taste, and no time. Friend groups who want to give something better coordinate pooling over WhatsApp and spreadsheets — who paid, how much, who orders, whose name goes on the card. The result is either forgettable cash or last-minute generic gifting.

## Who it is for

- **Primary:** the friend, 24–35, urban, attending a wedding in 2–6 weeks, budget roughly ₹1,001–₹5,001, discovers products on Instagram, decides in minutes.
- **The squad:** groups of 4–8 friends who would rather pool into one memorable hamper than give separate envelopes.
- **Secondary:** cousins and colleagues who need something appropriate but not boring.

## The product

- **Featured gifts first, not only hampers.** The landing page leads with individual gifts that can be bought on their own or combined.
- **Custom hampers:** 2–3 picks chosen by the buyer, matched to the couple, with a card from the squad. Multiple selection is allowed; 2–3 picks is the recommended hamper.
- **Price segments:** under ₹2,000 · ₹2,000–₹5,000 · ₹5,000–₹10,000 · ₹10,000–₹20,000. The segment selector lives in the mobile bottom bar and can be edited at any point, alongside live pick count and total.
- **Pooling is optional.** Buy solo by default; optionally share a pool link so the squad splits the cost by UPI with a visible split.
- **Optional 60-second quiz** (relationship, couple's vibe, squad size, wedding date) for people who don't know what to pick. It can be skipped; browsing gifts is the primary path.
- **Delivery promised against the wedding date**, confirmed with the buyer/squad before dispatch.
- **UPI-first checkout**, with final price, delivery charge and timeline shown clearly before payment.

### Featured range (indicative founding prices)

Curated from categories that sell in Indian wedding gifting — personalised keepsakes, premium hampers, ritual sets and experiences. Prices are indicative until suppliers are locked; final curation and price are confirmed before payment. No fake reviews, no invented claims.

| Segment | Examples |
|---|---|
| Under ₹2k | Personalised couple keepsake · artisan mithai & dry-fruit box · scented candle ritual set |
| ₹2k–₹5k | Premium chai ritual hamper · handloom textile piece · couple experience voucher |
| ₹5k–₹10k | Luxury celebration hamper · home ritual collection |
| ₹10k–₹20k | Signature squad hamper · grand experience + hamper |

## Market (sourced, checked 30 Dec 2026)

- CAIT estimated **52 lakh weddings between 21 Nov and 15 Dec 2026**, with about **₹37,500 crore** spent on gifts and wedding accessories in that season.
- India's gifting market is roughly **$58B (2024, IMARC)**, growing about 9% a year; wedding gifting is the largest segment, but most of it is still cash, gold and physical retail.
- FNP's leadership has publicly noted India's gifting industry at **$75B+ with only ~$300M online** — the online wedge is early.

These are context numbers (SOURCED), not a forecast for NoLifafa.

## Current players

- **FNP / IGP:** mass online gifting, strong personalisation and hampers, weak on friend-group pooling and guest-side curation. FNP's playbook — quiz/poll mechanics, POV unboxing Reels, occasion storytelling — is the marketing reference.
- **Amazon / Flipkart:** generic, no wedding-guest guidance.
- **Etsy India / boutiques:** distinctive but slow and fragmented.
- **WedMeGood:** wedding planning for the couple, not gifting for guests.
- **Sagunly / Shagunly:** adjacent digital-shagun and shagun-tracking products; note the naming proximity when trademark-checking anything with "shagun".

## Brand, theme and vibe

- **Name logic:** the lifafa is the default; NoLifafa is the upgrade. Tagline: "No lifafa. One hamper, from the squad." Supporting line: "The shagun, sorted."
- **Voice:** English for now. Friend-group energy, confident and warm, meme-aware in marketing, trustworthy at checkout (families see the card). No uncle-energy, no stock shaadi clichés.
- **Palette:** marigold `#F5A623`, haldi `#FFC53D`, rani pink `#A4133C`, ink `#1A1210`, warm cream `#FFF8EE`. Festive without looking like a wedding-card shop.
- **Type:** bold display headlines, clean sans for UI.
- **Motifs:** torn envelope with a gift bursting out, marigold dots, confetti, squad avatars stacking into one hamper. Photography is UGC-first: real friend groups, pooling on phones, couple unboxing.
- **ShaadiScene later** shares the base palette and leans ink + rani pink for organiser credibility: "the whole shaadi, one scene."

## Go-to-market

Instagram-first, because that is where the customer decides:

- Reels built on the gifting dilemma ("POV: 10 envelopes vs one hamper"), unboxings, and quiz/poll mechanics.
- Quiz-led ads targeted at 22–35, metros, wedding-season interests; small test budget, kill/scale weekly on quiz completion → purchase.
- Landing page built for ad traffic: headline matches the ad hook, first mobile screen answers what/why/next-step with a price anchor, one repeated call to action plus a sticky bottom bar, no nav menu, objections answered in order (delivery date, split, what "custom" means, UPI), and a single fast page that loads inside Instagram's in-app browser on mid-range phones.
- Target: customer acquisition cost under 25% of average order value (ASSUMED until measured).

## Supply chain and operations

- Asset-light start: 3–5 artisan/D2C suppliers (Bengaluru/Delhi first), no inventory until roughly 50 orders.
- **ONDC exploration:** sellers join through a Seller Network Participant app, not ONDC directly; typically needs PAN, bank details, business registration/Udyam, GST if applicable, and a catalogue with photos, prices and stock. ONDC can be used both to source gift SKUs and to list hampers on buyer apps. Compare 2–3 seller apps on fees before onboarding.
- Custom hampers are assembled to order (2–3 picks + squad card) and dispatched against the wedding date.

## How this is being tested: BluSlate

NoLifafa is also a live test case for **BluSlate** (bluslate.yoppi.in), a tool for testing a business idea before spending real money. BluSlate's structure is seven steps, one loop, each answering one question and producing one artefact, all feeding a Founder Pack:

1. **Problem Discovery** — what problem is worth solving? → one-page problem brief
2. **Customer Discovery** — who has it, what is the evidence? → ranked needs with evidence
3. **Market Research** — how big, reachable, contested? → market size and competitor map
4. **Product Design** — what exactly should exist? → prioritised first version and business model
5. **Operations Setup** — how will it be delivered? → operating plan and cost base
6. **Go-to-Market** — who buys first, at what price, through which channels? → launch plan and funnel
7. **Launch & Growth** — what happens over time? → control room and what-ifs

Every number carries a label: **ACTUAL** (real sales/costs), **FIELD** (real interviews, with consent), **SOURCED** (dated statistic or competitor price), **ASSUMED** (a guess to test), **ESTIMATE** (worked out, with formula and range), **SYNTHETIC** (simulated; practice only, never proof). AI suggests, the founder decides; nothing outward — ads, supplier outreach, spend — happens without the founder's yes.

The learnings loop runs both ways: each NoLifafa week is logged in BluSlate format, assumptions are replaced by actuals as orders land, BluSlate simulates a month ahead, and real results score the simulation. Where the simulation is wrong — ad costs, ignored outreach, competitor response — that becomes a BluSlate product learning about Indian B2C wedding gifting.

## Assumptions to validate (not facts)

- Target customer, budgets and the 2–6 week wedding window are assumed until guest interviews (FIELD) confirm them.
- Quiz completion, conversion, average order value and CAC targets are assumed until ad tests produce actuals.
- Featured prices are indicative until supplier quotes land.
- Pooling demand is unproven; it is offered as a choice and measured, not assumed.

## Roadmap

1. **Validate (weeks 1–2):** 15 guest interviews; landing page smoke test on GitHub Pages.
2. **Catalogue and supply (weeks 3–4):** lock 30–50 SKUs across the four segments, shortlist suppliers and ONDC seller apps, quiz + hamper builder live.
3. **First orders (weeks 5–6):** Instagram ad test, first 10–50 orders, weekly real-vs-assumed review in BluSlate format.
4. **If gifting works:** ShaadiScene parent brand and the organising layer — live photos, event updates, room allocation, sub-group discussions — monetised through gift margin first, then per-wedding organising fees, photo/storage upsells and vendor commissions.

## Decisions log

- **30 Dec 2026:** Launch as NoLifafa; ShaadiScene as future parent brand. OneShagun was the runner-up name.
- **30 Dec 2026:** GitHub Pages hosting; no domain purchase for now.
- **30 Dec 2026:** Custom hampers of 2–3 picks (not "one gift"); "squad", not "the whole squad"; segments under ₹2k / ₹2–5k / ₹5–10k / ₹10–20k.
- **30 Dec 2026:** English only for now; quiz skippable; individual gifts featured alongside hampers; segment editing and multiple selection in the mobile bottom bar.
- **30 Dec 2026:** Pooling is a choice, not a direct requirement. First website draft judged not seamless; to be improved by the founder. This README is the product record; code follows separately.

## Open questions

- Instagram handles @nolifafa / @shaadiscene availability (verify in-app and claim).
- WhatsApp number and checkout flow for order confirmation.
- Supplier shortlist and real SKU costs per segment.
- Trademark check before any "shagun"-adjacent naming or paid brand push.
