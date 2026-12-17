# AfterQuery strategic finance case: context and model basis

This file holds everything a new session needs to continue the AfterQuery (AQ) case prep: the brief, the decisions made so far, the state of each slide, the working conventions and the full basis of the financial model.

## Files

- `AfterQuery-Investment-Proposal.html` is the presentation as one self-contained HTML file. Open it in a browser and use the arrow keys to step through.
- `afterquery-workbook.xlsx` is the workbook. It has three tabs (Market sizing, Financial model, 90-day ask), all with live formulas. Assumptions sit on the left; calculations and the model sit on the right.
- `AfterQuery-Investment-Proposal.pdf` is the PDF export: six 1600×900 vector pages (1200×675pt) with real, selectable text, sources open and toggles hidden. It is built by `pdfvec.js` in the scratchpad (also copied to `/home/user/deck/`): it plays each slide, opens the sources, injects print CSS (frames stacked at 1600×900, `#glow` and `#trail` hidden, since their 13,000px width made Chromium shrink pages to two-thirds) and calls Playwright `page.pdf`. Then `shrink.py vec.pdf small.pdf` (pikepdf) re-encodes the three large background textures (cover band, slide 5 "Defensible ground" panel and its mask) as JPEG, and downscales the 5000px sankey bitmap, which takes the file from 2.6MB to about 0.6MB; text and charts stay vector. For speed, the print CSS also drops the frosted-glass effects (`backdrop-filter`, the three translucent `.frame::before` gradients, inset shadows and the grain filters), using an opaque gradient for the frame instead. Those layers made every page take about 2.2s to draw; now it is about 0.2–0.6s. Slides 3–5 fit 900px with sources open.
- The live artifact is at https://claude.ai/artifact/S4jT8d3GkuxxjazvLPUFn9 (slug `caf9dbdf-e9f7-4346-81e4-0cabc84b596a`). It is private to the owner and titled "AfterQuery Investment Proposal" (renamed from "Where AfterQuery goes next" at the user's request).
- The Python model the deck was built from is `plan.py` (in the session's working folder `/home/user/deck/model/`, not in this repo). The workbook reproduces it exactly.

## The brief

This is an onsite case for a Strategic Finance Lead role at AfterQuery, an AI training data company.

- **Part 1.** Where should AQ invest up to $20M in a new area in 2027? The answer needs:
  - a map of the areas: who buys, what they pay for and how big each is, with sources;
  - a plan for one area: customer, product, pricing, whether to build, buy or hire, revenue for 2027 and 2028, margin and cash;
  - how we win;
  - a 90-day ask.
- **Format.** A memo of at most 2 pages or at most 5 slides, plus a workbook, sent the day before. AI use must be disclosed and assumptions must be stated.
- **Part 2.** Sales compensation, discussed onsite. Not started yet.

## Working conventions (user preferences)

- Every figure is sourced or labelled as our assumption. Nothing is made up.
- Slides are 1600×900 frames, light mode only.
- Sentence case everywhere except the cover title, which is title case; no all-caps.
- No blue anywhere, including input cells in the workbook. The one exception, at the user's request: the quarterly revenue bars on slide 4 are blue (#3F6A94). The workbook marks inputs with brown bold text on a beige fill.
- The palette is warm browns and umber, with green (#2E7A50) for gross profit and red (#9C4532) for negatives.
- Boxes use outlines, not heavy top borders.
- Titles fit on one line and are full sentences.
- Choices go to the user as multiple choice with a recommendation.
- Prose is run through the humanizer skill.

## The deck (slide by slide)

The slides sit 600px apart on one horizontal path. Menu chips at the top (Cover, Market forces, Opportunity, Economics, How we win, Decision) jump to each slide (a mouse click blurs the chip, so its keyboard focus ring only shows when tabbing), and the bottom-left slide label is hidden. Every slide has a page number in the bottom-right corner. The arrow keys always move the slides, even after clicking a button or the chart. Slide moves take about 0.7 to 1 second and content fades in over about 0.8 seconds, each item about 80ms after the last, rising 14px. The camera fits each slide closely, and the frosted glass is thin enough that the threads show faintly. Each "Sources" toggle opens its list in place, and the slide grows to fit it.


1. **Cover.** "AfterQuery Investment Proposal" in title case, the subtitle "Invest in enterprise specialization. Approve up to $2.85M in annual commitments during the first 90 days.", the byline "Praneeth Kandula / December 2026", and a gradient band with no text in it.
2. **Futures.** "Four key drivers shape the future of the AI data market."
   - A dark box on the left lists the four drivers: outsourcing, specialization, human judgment and expert willingness.
   - A shared-trunk sankey (from the "Sankey 2 · Shared trunk" reference, at 5/6 scale) leaves the box as one trunk and splits into four future cards. Each branch's width shows the probability: arms race 50%, boutique boom 30%, recursive self-improvement 15%, music stops 5%. The top two branches end level with the top of their cards; the bottom two (recursive and music stops) are centred on their card titles. The sankey sits behind the drivers box. The sankey draws in from left to right over about 1.9 seconds with a soft, feathered edge when the slide opens.
   - Recursive self-improvement card text: "Models make their own training data and rewards where answers can be checked. People define what is correct in harder-to-verify fields and provide general oversight." (kept to three lines so the title stays level with its sankey branch)
   - Each card shows the description on the left and the four driver ratings on a three-point scale on the right (for example, 3/3 Few buyers).
   - Future colours: arms race #B07548, boutique boom #3E7A53, recursive #7A58A6, music stops #A44848. The drivers box is #3A2718.
3. **Map.** "Enterprise specialization is the most future-proof investment."
   - The enterprise specialization card sits on the left, lightly highlighted. Its "Why they buy" reads: "Off-the-shelf models miss the work that is specific to a firm. Custom data, evaluation and implementation close that gap, which cuts costs and raises productivity." It shows how the area fares in each future: Solid, Strong, Mixed, Solid. The recursive line reads: "Models can’t reliably make judgment calls like taste or tone, and every firm works differently, so expert data and guided implementation still matter."
   - The other four areas sit in a 2×2 grid on the right: data acquisition, RL environments, benchmarks and physical AI.
   - A "Sizing methodology" toggle and a Sources section complete the slide.
4. **Plan.** "Enterprise specialization could earn $102M of revenue in two years." (15.75 + 86.55; the user asked for a two-year title that names revenue)
   - Four key-assumption boxes on the left: customer, product, pricing, and cost and cash. The user removed the "cash bottoms at $18.1M" bullet (the plan spends about $16.8M in 2027 of the $20M). Boxes use `flex:1 1 auto`, so spare height is shared evenly.
   - Three quarterly charts on the right: revenue, gross profit, and cash collected against cash spent with the net. The gross profit header shows each year's margin: "2027 $8.9M (56%) · 2028 $53.5M (62%)" (gen.py writes it). The staffing bullet says "G&A at 20% of S&M and R&D".
   - A "Full P&L" toggle shows the quarterly P&L table.
5. **How we win.** "Competitors are closing in, so what we decide now shapes who wins." (The user wants the point to be the decisions made now, not timing.)
   - A competitive chart. Scale AI, Surge and AfterQuery sit close together on revenue concentration, slightly above Mercor.
   - Four tiles:
     1. Build an aggressive outbound go-to-market motion.
     2. Turn model failures into proprietary infrastructure: "Every engagement adds the failure modes we find to our library of evaluations, rubrics and training environments, so each new project starts further along." (one sentence; the user removed "without the customer’s data") (The user chose the compounding framing.)
     3. Land one bundle, then grow by workflow.
     4. Keep each customer's data secure: "73% of executives name data privacy and security as their top AI risk¹. Making security part of every sales conversation builds trust with buyers early." (the user kept the original wording)
6. **90-day ask.** "Approve $2.85M to accelerate the enterprise pipeline in 90 days."
   - A cost table, $2.84M in total (see the model basis section). There is no closing line under it.
   - Three milestones, each with a target and a decision (from the user's table). Labels start with a capital letter, and there is no "Decision" label above the decision text:
     - day 90: 2+ committed design partners. Decision: pause expansion if customers won't commit to paid engagements.
     - month 6: $200M+ qualified pipeline. Decision: reassess the go-to-market motion if qualified demand is materially below plan.
     - initial deployments: 2–3× projected gross profit over acquisition cost. Decision: reprice or narrow the offering if the economics fall short. The model now gives about 3.1× ($1.87M ÷ $0.61M), with a $3M bundle and commission at 5%.

**Open items:**

- Verify the Deloitte figure: 73% name security as their top risk.
- Write the AI-use disclosure.
- Prepare Part 2 on sales compensation.

## Model basis now: the user's workbook v5 (Dec 16, 2026)

The deck now follows the user's own workbook (`AfterQuery_Market_Size__Model_Workbook.xlsx`; latest upload `7f844daa-…`, Dec 17, which only changed the benchmarks enterprise count to 500–600; before that `ad2c4379-…` rebased the enterprise TAM, and `4f852582-…`, Dec 16, which cut the bundle price from $3.5M to $3M; the one before, `69dcadb1-…`, cut commission from 8% to 5% of bookings). v4 changed only the Financial model tab: signings 0/1/4/5 in 2027 and 10/8/6/6 in 2028, customer success 2 → 4, marketing at least $0.05M a quarter, and 2028 formulas now use the E columns. Do not edit the user's workbook; read it only. Sections further down describe the older $3M model and are kept for history.

- **Market sizing.** On the map cards, headline sizes are whole numbers: $2–5B for enterprise, $1–2B for data acquisition, $3–6B for RL, $80–220M for benchmarks and $120–360M for physical AI. Benchmarks' headline and strip total are rounded to the nearest $10M at the user's request. The formula strips keep the decimals.

  | Area | Size |
  |---|---|
  | Enterprise (upload `ad2c4379-…`): Fortune 1000 × 50–60% deploying (KPMG) × $15–20M LLM spend per company (a16z) × 30–40% specialization share (illustrative assumption) | $2.25–4.8B (strip shows $2.3–4.8B) |
  | Data acquisition: sell rates 0.5/2/3% low, 1/4/6% high; 617–1,234 sellers; $828M–1.7B paid; ÷0.7 | $1.2–2.4B |
  | RL: $0.75–1B per lab (The Information) × 4–6 labs | $3–6B |
  | Benchmarks (upload `7f844daa-…`): labs 15–20 × 4–6 releases × 15–20 runs × 100 tasks (Mercor) × $500 (Epoch) = $45–120M; enterprises 500–600 deploying (KPMG) × 45–55% × 2–4 × $25K = $11–33M; total cost $56–153M; ÷0.7 | $80.4–218.6M (shown as $80–220M) |
  | Physical AI: 10M h × 4–6% × $30–40 × 10–15 companies | $120–360M |

  - Map sources are numbered [1]–[10] to match the workbook: Census, micro1/Polyshares/Spirit, The Information "Co-Workers" (Sep 16, 2025), Vals AI, Mercor APEX, Epoch AI, KPMG, LangChain, Goldman Sachs, a16z.
  - The a16z article (read via a16z.news; a16z.com was blocked until the session moved to the personal "orbit" environment) gives average enterprise LLM spend of ~$4.5M → ~$7M over two years, expected ~$11.6M this year (+65%), and application spend of nearly $6M. It does not state $15–20M; that is the user's 2027 figure (in line with continued 30–65% growth from $11.6M). The old $8–10M "app spend" had no match in the article.
  - The 30–40% share is the user's assumption. Supporting ceiling: Futurum press release, Feb 25, 2026 (AI infrastructure decision-makers at enterprises with $100M+ revenue; sample size not stated): fine-tuning 17.2% + domain-specific training 23.3% = 40.5% of "primary enterprise AI workloads" (the release calls it compute consumption in one place and the primary workload in others; not spend; respondents run their own hardware). Floor: our $3M bundle is 26% of $11.6M. Counter-evidence: a16z says enterprises moved away from fine-tuning; Menlo 2026 says Anthropic and OpenAI take 86% of enterprise LLM API spend.
  - Slide 3 strip labels the input "$15–20M, 2027 LLM spend, est. from a16z¹⁰".
  - Slide 4 pricing (user's wording): heading "$3M a bundle; half add a $150K-a-year retainer"; bullet "$3M represents 15–20% of projected annual enterprise LLM spending³, targeting workflows with measurable productivity improvements and cost savings" ($3M ÷ $15–20M). The product bullet was trimmed to "…by experts and our engineers" so the slide fits 900px.
- **Model inputs.**
  - Bundle: $3M, which fits within the $4.5–8M a year each company could spend on specialization ($15–20M × 30–40%); retainer: 5% of the price ($150K) with a 50% attach rate.
  - Retainers start at signing + 4 in the user's row 7.
  - Delivery is costed over a 2-quarter ongoing window: engineers $0.8M per active project-year, leads $0.06M (75% billable). That is about $1.13M a bundle, a 62% margin.
  - Sales leads 1 → 2, AEs 4 → 8, CS 4 → 6, platform engineers 4 → 8. R&D materials are $12K per R&D head.
- **Outputs (v5, $3M bundle).**

  | | 2027 | 2028 |
  |---|---|---|
  | Revenue | 15.75 | 86.55 |
  | Gross profit (margin) | 8.85 (56%) | 53.54 (62%) |
  | Operating profit | −1.08 | 22.71 |
  | S&M | 6.11 | 21.88 |
  | Collected | 15.0 | 75.1 |
  | Spent | 16.8 | 63.8 |

  - Gross margin over the two years is 61%.
  - Cash is lowest at $18.1M in Q2 2027, a draw of about $1.9M.
  - Net cash in Q2 and Q3 2028 is −$0.02M and −$0.03M; the chart shows two decimals when a net rounds to zero.
- **90-day ask: $2.84M (titled $2.85M); the user confirmed keeping $2.85M with customer success.** Refined to the v4 model, which staffs 2 CS from Q1 2027.
  - Sales lead and 4 AEs: $1.40M.
  - Customer success, 2 at $200K: $0.40M.
  - 2 FDEs at $400K: $0.80M, hired by month three. The model's first bundle starts in Q2 and needs 2 engineers.
  - Conferences: $0.15M.
  - Lists: $0.04M.
  - Incentive pool: $0.05M.
  - Pipeline: $200M+ (10 signings at a 10–15% close rate = 67–100 opportunities × $3M).
  - Return: $1.87M gross profit ÷ $0.61M cost to win ($6.11M ÷ 10) ≈ 3.1×. The slide target stays at the user's 2–3×.
- **Full P&L table.** It mirrors the workbook rows, including the S&M and R&D detail lines, with FY columns after each year's quarters. Every cell was checked against the workbook. Rounding is half up, as in Excel.
- **Mobile (≤760px).** A final override block at the end of the CSS handles the phone layout:
  - the cover subtitle wraps (its nowrap had widened the page to 1,412px);
  - the hero band is 170px;
  - future-card titles wrap;
  - formula values wrap;
  - the plan charts are full width with larger SVG labels and no per-bar cash labels;
  - the competitor-map labels are 26 units;
  - the milestone tiles are stacked.
- The slide 4 charts and P&L are generated by `upd/gen.py` in the scratchpad from the workbook's cached values.

## Market sizing basis (2027)

### Enterprise specialization (our pick): ~$3B
- Start with the 2,000 largest companies, public or private.
- × 50% already deploying agents (KPMG) = 1,000 companies.
- × $6M average AI app spend (a16z) = $6B.
- × 50% because we capture the data and model work, not the app layer = $3.0B.

### Data acquisition: $1–2B (point estimate $1.19B)
The base is about 86K US firms with 50+ staff in finance, professional and business services, education and health (Census).

| Firm size | Firms | Sell once (rate: count × price) | Lease yearly (half as many, price +20%) |
|---|---|---|---|
| 50–499 staff | 74.6K | 0.5%: 373 × $250K | 187 × $300K |
| 500–4,999 | 9.2K | 2%: 184 × $1M | 92 × $1.2M |
| 5,000+ | 2.0K | 3%: 61 × $4M | 31 × $4.8M |
| Paid out | | 618 firms, $522M | 310 firms, $313M |

- Total paid to firms: $522M + $313M = $836M.
- Middlemen keep 30%, so total spend is $836M ÷ 0.7 = $1.19B.
- Publisher content licensing (about $0.5–1B) is excluded because labs buy it directly.
- Prices are anchored on micro1's tiers, Polyshares and the Spirit Airlines data auction.
- The workbook uses firm counts rounded to the nearest 100, so the 5,000+ tier gives 60 sellers and the total is $1.18B. Enter exact Census counts to match the deck.

### RL environments: $4–6B
- About $1B a year per frontier lab (Anthropic's reported spend, per The Information via TechCrunch; Epoch AI and SemiAnalysis).
- × 4–6 frontier labs = $4–6B.
- Open-weight labs are excluded.

### Benchmarks: $0.1–0.25B (calculated $134–246M)
- **Labs:** 15–20 labs (Vals AI) × 6 releases × 15–20 runs each × $50K per run (100 tasks × $500, Epoch AI) = $68–120M.
- **Enterprises:** 1,000 deploying × 52% running offline tests (LangChain) × 2–4 runs × $25K per run (50 tasks × $500) = $26–52M.
- Total cost is $94–172M. Divided by 0.7 for a 30% provider margin, that gives $134–246M.

### Physical AI: $0.15–0.2B (calculated $143–214M)
- 10M hours of robot data needed (Goldman Sachs expert call) × 5% collected in 2027 = 500K hours.
- ÷ 0.7 because 30% is unusable ≈ 714K hours.
- × $20–30 an hour × 10 companies = $143–214M.

### Sources
1. U.S. Census Bureau, Statistics of U.S. Businesses, 2022 (released Apr 2025)
2. micro1 published payment tiers, 2026; Polyshares, 2026; Spirit Airlines data auction (Skift, Fortune), 2026
3. TechCrunch, "Silicon Valley bets big on 'environments' to train AI agents," Sep 21, 2025, citing The Information
4. Vals AI model pages, Dec 2026 (2026 releases: 106 closed, 75 open-weight)
5. Epoch AI, "An FAQ on reinforcement learning environments," Jan 12, 2026, including SemiAnalysis figures
6. KPMG AI Quarterly Pulse, Q1 2026 (US companies with $1B+ revenue)
7. LangChain, State of Agent Engineering, 2026 (52% of teams run offline evaluations), via secondary summaries
8. Goldman Sachs, "China AI Robotics: Expert Call on Frontier Foundation Models in Physical AI & Embodied Robotics," Oct 2026 (one robotics engineer's estimate), via Devdiscourse
9. a16z, "Leaders, gainers and unexpected winners in the Enterprise AI arms race," survey of 100 Global 2000 CIOs, Jan 30, 2026

Plan slide sources: KPMG; PwC, "2026 AI Performance Study," Apr 13, 2026 (1,217 executives; the top 20% capture 74% of AI returns); a16z.

## Financial model basis (quarterly, Q1 2027 to Q4 2028, $M)

### Inputs
- **Signings:** 2, 3, 3, 2 bundles in 2027 (10 in total) and 10, 8, 7, 5 in 2028 (30 in total). They are weighted to Q1 and Q2, once budgets are approved.
- **Bundle:** $3.0M, half of a $6M AI app budget. Revenue is recognised 25% / 50% / 25% over the quarter of signing and the two quarters after it.
- **Retainer:** $150K a year (2 of 4 workflows refreshed × 50 tasks × $1,500), with a 50% attach rate.
  - It starts the quarter after delivery ends, which is signing quarter + 3.
  - Refresh work costs $100K a year per retainer.
- **Delivery cost per bundle: $1.14M**, a 62% gross margin.
  - **Expert tasks:** 4 workflows × 150 tasks × $1,000 = $0.60M. The task cost includes labour, from a mix of outside experts and internal engineers.
  - **Deployed engineers:** 3 × $400K × 0.5 years ÷ 1.5 bundles each at once = $0.40M.
  - **Team leads:** a $400K lead, 50% on delivery, across 5 bundle teams = $0.04M.
  - **Compute and evaluation:** $0.10M.
  - Delivery costs follow the same 25/50/25 schedule as revenue.
- **Sales and marketing:**
  - account executives, 4 in 2027 and 8 in 2028, at $250K;
  - customer success, 4 then 8, at $200K;
  - commission at 8% of bookings, paid at signing;
  - $100K of T&E a year per account executive;
  - a sales lead at $400K a year from Q1 2027;
  - marketing at 15% of revenue.
  - Conferences are covered by T&E and marketing, so they have no separate line.
- **R&D:** platform engineers, 4 then 8, at $400K, plus an R&D lead at $500K.
- **G&A:** 20% of sales and marketing plus R&D.
- **Cash:**
  - Starting cash is $20M.
  - 50% of the bundle price is paid at kickoff, before work starts (the model's "signing" quarter is the quarter the deal is paid and kicked off), and 50% the quarter after delivery ends (signing quarter + 3). Delivery ends mid-quarter, so that is about 3 months after delivery, which matches what a current AQ contact (Song) said about existing clients. The user chose to keep this timing; delaying the final payment by half a quarter would raise the draw from $3.6M to $5.1M.
  - Retainers are collected a quarter in arrears.
- **Team:**
  - account executives + customer success + platform engineers + 2 (R&D lead and sales lead);
  - plus deployed engineers implied by delivery cost (cost ÷ $0.1M a quarter);
  - plus team leads implied the same way.

### Outputs
| | FY 2027 | FY 2028 |
|---|---|---|
| Revenue | 23.3 | 81.1 |
| Gross profit (margin) | 14.4 (62%) | 50.0 (62%) |
| Sales and marketing | 8.5 | 24.2 |
| Operating profit | 1.7 | 16.6 |
| Cash collected | 18.0 | 72.5 |
| Cash spent | 21.6 | 64.5 |
| Cash at year end | 16.4 | 24.4 |

- Quarterly revenue: 1.5, 5.25, 8.25, 8.29, 12.84, 22.65, 24.94, 20.62.
- Cash is lowest at $16.4M in Q4 2027, so the plan draws about $3.6M of the $20M.
- Gross profit per bundle is $1.86M. The cost to win a bundle is $0.85M (2027 sales and marketing ÷ 10 signings). The ratio is 2.2×, shown as 2×.

## 90-day ask ($2.44M, titled $2.5M)
| Item | Full-year cost | In the P&L? |
|---|---|---|
| Sales lead ($400K) and 4 account executives ($250K), hired in month one | $1.40M | Yes, same cost |
| 2 forward deployed engineers at $400K, needed for early enterprise deployments | $0.80M | Yes, costed per bundle in cost of delivery |
| Key conferences, three a year | $0.15M | Yes, inside T&E and marketing |
| Prospect lists and contacts | $0.04M | No |
| Dedicated incentive pool, $10K each for the sales lead and 4 account executives | $0.05M | No |

Milestones:

- **Pipeline.** 10 signings at a 10–15% close rate need 67–100 opportunities at $3M each, which is $200–300M. The slide shows this as $200M+ by month six.
- **Close rate.** 10–15%, tracked in the CRM.
- **Return.** 2× gross profit per bundle over the cost to win it.
