# Slide anatomy, slide archetypes, chart conventions and classic frameworks at McKinsey, BCG and Bain

Evidence tags used on every finding:

- **[PRIMARY-DECK]** = read directly from a real firm deck (I extracted the full text of McKinsey's 39-page "USPS Future Business Model" deck, 2 March 2010, with `pdftotext -layout`; layout positions are inferred from the text layout, not from viewing rendered pages).
- **[PRIMARY-FIRM]** = the firm's own website / publication.
- **[BOOK-VIA-SECONDARY]** = Zelazny's book content as reported by a third party (I could not open the book text itself; O'Reilly returned HTTP 403).
- **[VENDOR]** = think-cell / Mekko Graphics documentation or marketing.
- **[BLOG]** = training site / ex-consultant write-up / vendor blog. Treat as secondary claims.
- **[SNIPPET]** = taken from a search-result summary only; the page itself was not fetched (or the fetch failed). Lower confidence; verify before quoting.

Main primary deck URL (archived by University of North Texas): https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf (hereafter "USPS deck"). The USPS index page notes the posted March 2 presentations "vary slightly from those shown during the actual event" — [USPS index page, SNIPPET](https://webarchive.library.unt.edu/web/20130217190835/http://zh-about.usps.com/transforming-business/future-postal-service.htm).

---

## 1. Standard elements of a consulting slide and their rules

### Takeaway
A consulting slide has three zones: a header (optional section tracker + full-sentence action title of at most two lines), a body (one exhibit with its own chart title and a units line, plus callouts/right-hand "so what" text), and a footer (numbered footnotes, then a "SOURCE:" line bottom-left, firm name and page number bottom-right). This structure is directly observable in McKinsey's 2010 USPS deck; the naming of the parts ("sticker", "kicker", "tracker") comes mostly from training blogs.

### Cited Findings

**Verified in a real McKinsey deck (USPS, 2010)**

- [PRIMARY-DECK] **Tracker/breadcrumb above the title.** Every content slide carries a short section label on its own line above the action title, matching the agenda item, e.g. "Recent Context", "Base Case", "Base Case: Volume Declines", "Base Case: Revenue Projection", "Base Case: Fixed Cost of USO", "Fundamental Change: Products and Services". The label may add a sub-topic after a colon. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Action titles are full declarative sentences, 1–2 lines, usually containing a number.** Verbatim examples: "USPS is experiencing unprecedented losses" (1 line); "Losses have been driven by volume declines, RHB pre-funding requirements and limitations on cost savings" (2 lines); "Retiree Health Benefit funding requirements are a significant burden, equal to 12% of total revenue in 2010"; "The 'Actions within Postal Service control' case leads to a loss of $15 Billion and cumulative losses of $115 Billion by 2020"; "Workforce costs continue to rise faster than inflation through 2020". No title in the extracted text runs beyond two lines. Titles are in sentence case with no terminal full stop. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Exception: descriptive titles on definition/structure slides.** A minority of slides use a noun-phrase title, e.g. "Definition of non-legislative and legislative change" and "Products and services opportunities for USPS". So "always an action title" is a strong default, not an absolute, in real decks. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Chart title + units line.** Each exhibit has a descriptive (non-sentence) chart title with the unit on a separate line directly beneath: "Net profit/loss / $ billions"; "Drivers of change in net income 2006 vs. 2009 / $ billions"; "Volume forecasts and actuals / Billions of pieces"; "First-Class Mail, Standard Mail and GDP growth / Cumulative increase from 1973, percent"; "USPS workforce / FTEs, Thousands"; "Pieces per FTE / Pieces per year, thousands"; "Workforce annual rate increase projections through 2020 / Percent". Units are spelled out ("percent", "$ billions", "Millions of hours"), not put in axis labels. When one unit applies to the whole slide it sits alone under the action title ("$ Billions", "Millions of work hours"). — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Two-panel body: exhibit left, interpretation right.** Slides 2, 4 and 6 pair a chart on the left with a titled text column on the right ("Key drivers", "PAEA implications", "Drivers of RHB requirements") holding 3–4 short bullets with dash sub-bullets. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Callouts/annotations sit on or under the bar they explain.** On the revenue waterfall, callout boxes under individual bars read "An additional 27 Billion pieces are forecast to be lost (15% of total). Assumes no loss due to elasticity" and "Prices forecast to rise with inflation"; on the net-loss column chart, labels above columns read "No rate increase 2003-2006" and "Postal Act 2006 signed into law". (Callout text appears doubled in the text extraction, which typically indicates a drop-shadowed text box.) — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Centre "so-what" box.** Slide 10 places a conclusion box in the middle of a four-quadrant layout ("These trends will continue to put pressure on USPS ability to provide affordable universal service"); slide 13 does the same in a 2x2 box layout. This is the in-body equivalent of a takeaway/kicker. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Footnotes.** Numbered with superscript digits attached to the item in the exhibit (e.g. "Revenue decline1", "20071", "-7.82") and listed bottom-left above the source as "1 Includes one-time $4 billion deferral", "1 Full Time Equivalent, based on work hours (includes overtime)", "1 Per Annum: Compound annual growth rate, 2010 to 2020". Footnotes define abbreviations, state calculation method and flag exclusions. A general "Note:" line precedes the numbered footnotes ("Note: All years in this document refer to Fiscal Years ending on Sept 30"). — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Source line.** Bottom-left, last line, formatted "SOURCE:" in capitals followed by semicolon-separated sources with no full stop: "SOURCE: USPS; P.L. 109-435 (PAEA)"; "SOURCE: USPS 2006 Annual Report; USPS 2010 Budget"; "SOURCE: BCG; Global Insights; USPS Financial Forecast Model"; "SOURCE: OPM estimates; P.L. 109-435". Order on the page is Note → numbered footnotes → SOURCE. Purely conceptual slides (10, 28–31) carry no source line. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Page number.** Bottom-right, formatted "McKinsey & Company | 2" (firm name, vertical bar, number); present on agenda slides too. No "page x of y". — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] **Top-right legend-as-sticker.** On slides 30 and 32 the top-right corner (the position blogs assign to stickers) holds a small colour key "Non-legislative / Legislative" that applies to the whole slide. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] No "Preliminary"/"Illustrative" stickers were found by keyword search in this (final, public) deck's text. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)

**Claimed by training blogs / vendors**

- [BLOG] A slide has three parts: action title (a sentence stating the key implication or insight), subheadings (name the data that proves the insight) and slide body (text, numbers, visuals, footer). "Each slide should also have a slide number and a source in the bottom section." Titles should be two lines or fewer and the same font size throughout. — [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)
- [BLOG] Action title: maximum 15 words, never more than two lines, active voice, quantitative where possible, a conclusion not a process; identical size and position on every slide. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- [BLOG] Good vs bad title: "Over the last 5 years, costs have grown 10% per year, which is double revenue growth" versus the passive "Historical development in Revenue and Costs". — [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)
- [BLOG] Subtitle: McKinsey "often uses" an optional subtitle in a smaller font; BCG's newer templates removed subtitles to maximise the action title; Bain not discussed. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- [BLOG] An alternative convention: one-line headline (the takeaway, with data) plus a subheading of max two lines that summarises the body and adds no new data. — [Mark Nold, Substack](https://marknold.substack.com/p/the-anatomy-of-a-slide-the-basics) (author's firm is not named)
- [BLOG] Seven-element checklist with positions: page number bottom-right; source and date bottom-left; footnotes bottom-left; action title top-left; charts; stickers top-right. — [Consultport](https://consultport.com/for-consultants/consulting-presentation-checklist-make-sure-to-include-these-7-elements/)
- [BLOG] Sticker vocabulary and meaning: "For discussion" (controversial, needs input), "Preliminary" / "Highly Preliminary" (not final), "Indicative" (numbers not fully accurate but directionally right), "Illustrative" (hypothetical numbers showing a relationship). Stickers "protect the presenter". — [Consultport](https://consultport.com/for-consultants/consulting-presentation-checklist-make-sure-to-include-these-7-elements/)
- [BLOG] "DRAFT" sticker until the team agrees a page is done, optionally with initials ("DRAFT MN"). — [Mark Nold, Substack](https://marknold.substack.com/p/the-anatomy-of-a-slide-the-basics)
- [BLOG] Breadcrumbs track location; needed once a document exceeds ~10 pages; use section names for long reports. Page number is a bare number, not "page/total". Logo once per page, same place, unobtrusive. — [Mark Nold, Substack](https://marknold.substack.com/p/the-anatomy-of-a-slide-the-basics)
- [BLOG] Source format examples: "Source: Company annual reports (2022-2024); McKinsey analysis" ([Deckary](https://deckary.com/blog/consulting-slide-standards)); "Source Organisation Name (Date). Document Name or URL." ([Mark Nold](https://marknold.substack.com/p/the-anatomy-of-a-slide-the-basics)). A source line is required for any quantitative claim ([Deckary](https://deckary.com/blog/consulting-slide-standards)).
- [BLOG][SNIPPET] The bottom-of-slide "bumper" statement is "oftentimes also called the 'Kicker'"; described elsewhere as a call-out box that reiterates the point at the bottom of the slide, "often overlooked by 'average' consultants". — [Medium, "Anatomy of a Million Dollar Slide"](https://medium.com/show-and-sell/the-anatomy-of-a-million-dollar-slide-d0911874bc4a); [Consultant's Mind](https://www.consultantsmind.com/2016/02/28/mckinsey-presentation/) (attribution between these two pages is from a search summary; not individually fetched)
- [BLOG] Fonts/colour claims: McKinsey Georgia titles + Arial body, "blue-heavy"; BCG green accent, chart-heavy with bold callouts; Bain red accent, "clean, selective emphasis"; max two font families and 3–4 colours; primary points in brand colour, secondary in grey. — [Deckary](https://deckary.com/blog/consulting-slide-standards) (unverified vendor blog; the 2010 USPS deck text cannot confirm fonts)

### Inferences
- A safe encoding of the footer is: `[Note: …]` → `[1 …, 2 …]` → `SOURCE: A; B; C` at bottom-left, `Firm | n` at bottom-right. The primary deck uses capitalised "SOURCE:", while blogs show "Source:"; either is defensible, capitalised matches the McKinsey artefact.
- The primary deck supports "tracker above title" as a real McKinsey pattern (2010 template). Blogs describing BCG dropping subtitles suggest the header zone differs by firm and by template generation; a generator should make tracker and subtitle optional.
- Stickers are a working-draft device; their absence from the public final deck is consistent with blog claims that they flag non-final content. A generator should apply stickers only when the content is actually hypothetical or preliminary.
- "Kicker/bumper/takeaway box" is not a universal element: the primary deck uses in-body so-what boxes and right-hand interpretation columns rather than a bottom banner.

### Gaps
- No primary BCG or Bain client deck was opened in this session, so firm-specific differences (BCG green/no subtitle, Bain red) rest on one vendor blog.
- Exact font sizes, margins and grid dimensions for any firm template: no reliable source found (Deckary explicitly gives none).
- Umbrex's "Building Strong Consulting Slides" page (https://umbrex.com/resources/the-consulting-career-guide/building-strong-consulting-slides/) returned empty content; Analyst Academy pages did not surface in search. Neither is represented here.
- The second McKinsey USPS deck ("Envisioning America's Future Postal Service", https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-march-2nd-presentation2.pdf) was located but not read.

---

## 2. The "one message per slide" rule and how the body proves the title

### Takeaway
Each slide carries one insight, stated in the action title; the body contains only the evidence for that sentence, and every element of the title must be traceable to something visible in the body. In the McKinsey USPS deck this holds literally: the numbers and nouns in the title reappear as labelled data points or callouts in the exhibit.

### Cited Findings
- [BLOG] "Every slide carries one message stated in an action title." Rule of thumb: the action title and the slide body should contain the same content — nothing in the title that is not in the body and nothing in the body irrelevant to the title; cut data you found but do not need. — [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)
- [BLOG] One exhibit per slide supporting the action title; 2–4 supporting arguments per slide; each slide should be explainable in 60 seconds (attributed by the blog to McKinsey training); a senior reader "may flip through a 50-page deck in five minutes", i.e. titles must carry the story alone. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- [BLOG] Body should focus on one idea per page and use a chart or diagram; detail should match audience needs. — [Mark Nold, Substack](https://marknold.substack.com/p/the-anatomy-of-a-slide-the-basics)
- [PRIMARY-DECK] Title-to-body proof, example 1: title "Losses have been driven by volume declines, RHB pre-funding requirements and limitations on cost savings" is proved by a waterfall whose bars are exactly "FY2006 Net income 0.9 → Revenue decline 15.8 → RHB pre-funding requirement 5.5 → Cost savings 12.6 → RHB deferral 4.0 → FY2009 Net income -3.8", with two text blocks beneath explaining the revenue bar ("Volume declines of 17%, driven by…") and the cost-savings bar. Each clause in the title maps to one bar. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] Example 2: title "…leads to a loss of $15 Billion and cumulative losses of $115 Billion by 2020" is proved by three side-by-side charts whose end labels are "-15" and "115", with a callout "Cumulative losses are reduced to $115B from $238B". The title's numbers are the highlighted end-points of the charts. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] Example 3: title "Recent reductions in workforce usage have been significant, but pieces per FTE still declined in 2009" is proved by two stacked charts, one per clause (FTEs 917 → 711; pieces per FTE 262 → 249). A two-clause title gets a two-exhibit body. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [PRIMARY-DECK] Read in sequence, the titles form a continuous argument (losses → drivers → volume worse than expected → inflection point → RHB burden → workforce response → base case → actions → fundamental change), i.e. the "horizontal flow" is achieved by titles alone. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)
- [BLOG] The executive summary usually follows Situation–Complication–Resolution and summarises the deck's arguments and evidence; Slideworks states McKinsey, Bain and BCG all use it. — [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)

### Inferences
- Encodable test: (a) every number in the title must appear as a data label, total or callout in the body; (b) every clause of the title must map to a distinct visual component (bar, panel or column); (c) if the title has two clauses joined by "but/and", expect two panels; three or more means split the slide.
- "One message" in practice permits two or three small charts on one slide when they jointly prove one sentence (slides 7, 27 of the USPS deck), so "one exhibit per slide" (Deckary) is stricter than actual McKinsey practice.

### Gaps
- No primary-source statement of the rule from Zelazny's "Say It With Presentations" or Minto's "Pyramid Principle" was retrieved in this session; the rule's wording here comes from blogs, and its practice from one McKinsey deck.

---

## 3. Recurring slide archetypes: when used and typical layout

### Takeaway
A small catalogue of layouts recurs. The best-evidenced in this session are agenda/tracker, column/line chart with right-hand text, waterfall, multi-panel chart, four-box with centre conclusion, definition table and option-grid slides (all seen in the McKinsey USPS deck), plus the 14 layouts listed by StrategyU. Layout descriptions for several archetypes on the requested list (maturity model, heat map, value chain, case-study box, issue tree) were not found in a citable source and are flagged as gaps.

### Cited Findings

**Observed in the McKinsey USPS deck** — all [PRIMARY-DECK], [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)

- **Agenda / contents as tracker (slides 1 and 9):** title "Contents", a four-item list ("Recent context", "Base case – minimal management actions", "Addressing the challenge", "Short term requirements"); the same slide is repeated at section breaks, and its items become the breadcrumb labels on content slides.
- **Chart + text column (slides 2, 4, 6):** chart ~left two-thirds with chart title and units; right third is a titled bullet column of 3–4 points. Used for "what happened and why".
- **Waterfall / bridge (slides 3, 12, 14):** start total at left, driver bars in between, end total at right; x-labels name each driver; values labelled on bars; explanatory text blocks or callouts beneath specific bars. Used both for explaining a historical change (net income 2006 → 2009) and for a forecast walk (2009 revenue $68.1B → 2020 revenue $69.3B; work hours 1,258 → 1,245).
- **Line chart with direct labels (slides 4, 5):** series named at the line end ("Upside forecast", "Base case forecast", "Downside forecast", "Actual"; "Standard Mail volume", "Real GDP", "First-Class Mail volume"); no legend box.
- **Stacked column with totals and a difference bubble (slides 6, 8):** segment values inside, totals above (10.1, 7.4, 7.7), legend entries as text near the chart; slide 8 shows two stacked columns (1,423 → 1,258) with a "-12%" difference label, alongside a pie splitting the reduction (74M/45%, 79M/48%, 12M/7%).
- **Two stacked charts sharing one time axis (slide 7):** broken-axis column chart on top, second metric underneath.
- **Four-box with centre conclusion (slides 10, 13):** four titled boxes of bullets around a central conclusion box; slide 10 groups boxes into two capitalised super-headers ("REVENUE TRENDS", "COST TRENDS") with small trend tags ("Declining steadily", "Rising but capped").
- **Three-panel small multiples (slide 27):** three charts side by side with panel titles ("Revenue and cost", "Net annual loss forecast", "Cumulative losses"), an "Actual | Forecast" divider and scenario labels.
- **Scenario line chart with shaded gap (slide 28):** lines for scenarios with end-point labels "($15B) FY2020", "($33B) FY2020", a "Break-even" reference line and a right-hand text column explaining each band.
- **Definition table (slide 29):** rows = categories ("Non-legislative", "Legislative"), columns = "Description" and "Examples", bulleted cells.
- **Option grid / columns of coded options (slide 30):** five column headers ("Products and services", "Pricing", "Service levels", "Workforce", "Public policy considerations"), each listing options with ID codes (R1–R3, P1–P3, S1–S4, W1–W2, G1–G3), colour-coded by the top-right key.
- **Funnel / screening slide (slide 31):** left "Source of ideas" → middle "~30+ revenue initiatives" with examples → right shortlisted options, with a box listing reasons for rejected ideas.
- **Lever table with impact totals (around slide 26):** rows of levers with bullets and a right-aligned "Total 2020 income impact ~ $0.5 billion" per group.

**Layout catalogue from a training site** — all [BLOG], [StrategyU "slide layouts"](https://strategyu.co/slide-layouts)

- **Big number:** one metric fills the centre with one or two lines of context beneath; supporting detail moves to the next slide.
- **Column chart:** the default chart slide; for comparisons, time series, distributions, rankings; preferred over pies.
- **Chart with insight callout:** chart takes about two-thirds of the slide; takeaway box on the right with an arrow to a specific data point.
- **Two-column comparison:** two parallel columns for before/after, option A vs B, current vs future state (the "from–to" layout).
- **Three things:** three pillars, each with icon and supporting text; only when content naturally has three parts.
- **Process flow:** horizontal steps connected by arrows, label + brief description each, optionally owners/deliverables/timing; keep to four or five steps.
- **Waterfall:** start value to end value with added/subtracted bars; used for revenue, cost or margin bridges to a target.
- **Funnel:** horizontal bars narrowing downward; highlight the biggest drop-off.
- **2x2 / framework grid:** two labelled axes, four quadrants, items plotted; used for prioritisation and portfolio decisions (e.g. impact vs effort); avoid when two axes oversimplify.
- **Harvey ball scorecard:** table with partially filled circles in place of numeric scores; for vendor evaluations or capability assessments where rough ratings are more honest than precise ones.
- **Quote + evidence:** stakeholder/customer quote on the left, supporting data on the right.
- **Timeline:** milestones on a horizontal line, phase bars above, risks/dependencies below, final milestone highlighted.
- **Dashboard:** four to six KPI tiles with trend indicators plus two deeper panels.
- **Executive summary:** three columns, typically Situation / Findings / Recommendation (or Problem / Analysis / Next steps); written after the analysis is complete.

**Other sources**

- [BLOG] Chart types named as MBB staples: waterfall (bridge/cascade), stacked bar, 2x2 scatter, bubble, mekko, radar, 100% stacked column. — [Consultport](https://consultport.com/for-consultants/consulting-presentation-checklist-make-sure-to-include-these-7-elements/)
- [BLOG][SNIPPET] Harvey balls are small circles partly filled to show a qualitative degree of completion or relative strength, suited to cases where numbers would imply false precision. — [Umbrex, Busy Consultant's Guide to Quantitative Charts](https://umbrex.com/resources/the-busy-consultants-guide-to-quantitative-charts/pie-and-doughnut-type-charts/). A dissenting view says the same effect can be achieved with colour shading. — [SlideMagic](https://slidemagic.squarespace.com/blog/2018/1/9/how-to-create-harvey-balls-in-powerpoint)
- [BLOG][SNIPPET] Marimekko shows size and mix simultaneously across categories and is a staple for market-structure analysis; waterfall visualises the positive and negative contributions that explain the gap between two values. — [Umbrex, Structural, Portfolio and Composition Charts](https://umbrex.com/resources/the-busy-consultants-guide-to-quantitative-charts/structural-portfolio-and-composition-charts/)
- [VENDOR] Mekko chart: two-dimensional chart using column width for total category size and column height for proportions; two variants, "Mekko chart with %-axis" (Marimekko, 100% columns) and "Mekko chart with units" (bar mekko). Waterfall "(sometimes called bridge chart) visualizes an additive calculation with subtotals"; build-up and build-down waterfalls are the same object in the tool. — [think-cell manual, waterfall](https://www.think-cell.com/en/resources/manual/waterfall) and [think-cell Mekko page](https://www.think-cell.com/lp/mekko-charts) (both [SNIPPET]; only the annotations page was fetched in full)
- [BLOG] Executive summary ("At A Glance") is the first slide, usually the hardest to write, structured Situation → Complication → Resolution. — [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)

### Inferences
- A minimum archetype set that is defensible from primary evidence: agenda/tracker, chart-plus-text-column, waterfall, direct-labelled line, stacked column with totals, small multiples, four-box with centre conclusion, definition table, coded option grid, funnel/screen. The rest of the requested list is supported only by training material or by general knowledge.
- "From–to" slides are a special case of StrategyU's two-column comparison; option-evaluation tables are a special case of the Harvey ball scorecard (options as columns or rows, criteria on the other axis).
- Recurrent proportions: chart ≈ two-thirds width with interpretation in the remaining third (both the McKinsey deck and StrategyU describe this split).

### Gaps
- No citable layout description was retrieved for: issue tree / driver tree, Gantt (as distinct from timeline), chevron headers, heat map, bubble chart, value chain, maturity model, case-study boxes, three-column text slides (beyond "three things"), and option evaluation tables. Their conventional layouts are common knowledge among practitioners but are unsourced here and should be sourced before being presented as fact.
- No BCG or Bain primary deck was examined, so archetype frequency by firm is unknown. The Bain Global Private Equity Report and McKinsey Global Institute reports named in the brief were not opened.
- Umbrex's chart guide and slide-template library (https://umbrex.com/resources/the-busy-consultants-guide-to-quantitative-charts/, https://umbrex.com/resources/powerpoint-slides/) look like the richest secondary catalogue but were only seen via search summaries.

---

## 4. Chart conventions

### Takeaway
The governing method is Zelazny's: decide the message, identify which of five comparison types it implies, and only then pick one of five chart forms. On top of that sit house conventions that are visible in real decks and built into think-cell: direct labels in place of legends, values on bars in place of gridlines, totals above stacks, CAGR and difference annotations, units under the chart title, and footnote → source ordering.

### Cited Findings

**Zelazny (Gene Zelazny, long-time McKinsey director of visual communications; "Say It With Charts")**

- [BOOK-VIA-SECONDARY] Five chart forms: pie, bar (horizontal), column (vertical), line, dot (scatter). Five comparisons: component, item, time series, frequency distribution, correlation. — [Selling Power, "A Primer on Charts", quoting Zelazny's Say It With Charts Complete Toolkit (McGraw-Hill, 2007)](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts); book outline at [O'Reilly](https://www.oreilly.com/library/view/say-it-with/9780071369978/ch01.html) (403 on fetch; structure confirmed only via search summary)
- [BOOK-VIA-SECONDARY] Mapping and trigger words: **component → pie** (cue words "share", "percentage of total", "accounted for x percent"); **item → bar** (cue words "larger than", "smaller than", "equal"; each bar is a separate item); **time series → column or line**; **frequency distribution → column or line**; **correlation → dot** (cue words "related to", "increases with", "varies with"). — [Selling Power](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts)
- [BOOK-VIA-SECONDARY] Column vs line: column charts "emphasize levels or magnitudes" and suit activity within a set period; line charts emphasise "movement and angles of change" and suit data carried over between periods (e.g. inventory). For frequency distributions use columns for five to seven ranges and a line for more. — [Selling Power](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts)
- [BOOK-VIA-SECONDARY] Usage mix: pie is the most popular but "least practical" form and should be under 5% of charts; bar is the "least appreciated" and should be about 25%; column and line together about half; dot about 10%. — [Selling Power](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts)
- [BOOK-VIA-SECONDARY] Bar-chart labelling: show values with a scale at the top or numbers at the bar ends, not both. Dot charts: draw the expected-pattern line so readers see how points fall relative to it. — [Selling Power](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts)

**Conventions observed in the McKinsey USPS deck** — all [PRIMARY-DECK], [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)

- **Data labels replace the value axis.** Column, stacked column and waterfall charts print the value on or above each bar (3.9, 3.1, 1.4, 0.9, -2.8, -3.8…) and show no y-axis scale; line charts keep a sparse y-axis (e.g. 160–240 in steps of 10; 0–400 in steps of 50).
- **Direct labelling.** Line series are named at the line; stacked segments are named beside the first column ("Non-career", "Overtime", "Career"); legends appear only as two short text entries when unavoidable.
- **Totals above stacks**, segment values inside (10.1 over 8.4 + 1.7; 1,423 and 1,258 over Career/Overtime/Non-career).
- **Rounding.** One decimal for $ billions (15.8, 12.6, 5.5), integers for large counts with thousands separators (1,423; 1,258), whole percents (12%, 45%, 48%, 7%); approximations flagged with a tilde ("~150 million delivery points", "~ $0.5 billion").
- **Growth annotation.** Growth rates are written on the chart as "(1.5%) per year", "Cost +1.5% p.a.1", "Revenue +1.2% p.a.1", with the footnote "1 Per Annum: Compound annual growth rate, 2010 to 2020"; negatives in accounting brackets — "(1.5%)", "($15B)", "($33B)".
- **Difference annotation.** A percentage change between two columns is shown as a label between them ("-12%" between 2007 and 2009 work hours).
- **Time axis abbreviation.** First and last years in full, intermediate years as two digits: "2000 01 02 03 … 09 2010"; "2003 04 05 06 07 08 09 2010".
- **Broken axis** is used and marked with a 0 baseline when the scale does not start at zero ("700 … 0" under the FTE columns; "160 … 0" under volume lines).
- **Actual vs forecast** split is labelled on the chart ("Actual | Forecast"); reference lines are labelled in words ("Break-even", "Inflation (CPI at 1.9%)"). Forecast ranges are labelled as ranges ("1.3-2.5", "2.0-4.0", "4.7-5.2").
- **Units** under the chart title, in words; currency shorthand "$68.1 B" on chart totals.
- **Footnote and source order:** "Note:" → numbered footnotes → "SOURCE:"; third-party analyses are credited by firm name in the source line ("SOURCE: BCG; Global Insights; USPS Financial Forecast Model").

**think-cell documentation (defines the standard annotation set)** — all [VENDOR], [think-cell manual, chart annotations](https://www.thinkcell.com/en/resources/manual/chartdecorations)

- **Level difference arrows** compare two segments/points; **total difference arrows** compare column totals. Each cycles through three modes: single-ended arrow with relative (%) difference, double-ended arrow with absolute difference, reverse single-ended with relative difference. The label is a bubble that moves beside the arrow when the arrow is too small.
- **CAGR arrow**: computed from column totals, updates with data; n = number of years in the date range read from the category labels (30/360 day count when not whole years). Default: one arrow from the selected category to the last category; selecting several categories gives one CAGR per successive pair (e.g. historical vs forecast periods).
- **Series CAGR** is a separate label per series (not from totals), set through the series label content — the usual "CAGR column" to the right of a stacked chart.
- **Value line**: a line parallel to the x-axis, defaulting to the arithmetic mean of column totals (weighted mean in a Mekko), labelled left or right.
- **100% indicator**: shown by default beside 100% stacked charts and %-axis Mekkos.
- **Series connectors** join the tops of the same segment across adjacent columns; waterfalls need the waterfall-specific connector; **universal connectors** can link any two points, including across charts, and are purely visual.
- [BLOG][SNIPPET] CAGR arrows are available on column, bar, combination, line, area and waterfall charts. — [Slide Science](https://slidescience.co/difference-arrows-cagr-arrows-think-cell/)

**Training-blog claims**

- [BLOG] No decorative elements (3D charts, clip art); accent colour only to highlight key data, grey for secondary points; keep colour meaning consistent across the deck (e.g. green for positive). — [Deckary](https://deckary.com/blog/consulting-slide-standards)

### Inferences
- Encodable chart-selection rule (from Zelazny as reported): parse the title for cue words → comparison type → chart form; default to column/line (~50%) and bar (~25%); require a justification for a pie; use scatter only for a "varies with" message. Waterfall, Mekko and stacked variants are later consulting extensions of the column/bar forms for component-over-item or component-over-time messages (the think-cell manual treats them as distinct chart types).
- The look of consulting charts (labels on bars, no y-axis, CAGR bubble, difference arrow, connectors, 100% marker) coincides feature-for-feature with think-cell's annotation menu; the 2010 McKinsey deck already shows the hand-written equivalents ("+1.5% p.a.", "-12%").
- Suggested number formatting rule from the primary deck: at most three significant digits; one decimal for billions; no decimals on percentages unless the differences are below one point; tilde for estimates; brackets for negatives in financial contexts.

### Gaps
- Zelazny's explicit three-step wording (message → comparison → chart form), and his rules on sorting bars, gridlines, legends and scale treatment, could not be quoted from the book: the O'Reilly excerpt returned 403 and only a magazine summary was readable. Sorting bars by size and highlighting one series in an accent colour are widely taught but unsourced in these notes.
- think-cell's pages on axes, gridlines, legends, labels and totals were not fetched (the annotations page links to them: https://www.thinkcell.com/en/resources/manual/).
- The CAGR formula appears on the think-cell page only as an image; the standard formula (end/start)^(1/n) − 1 is not quoted from the source.
- No source found for firm-specific colour-highlighting rules.

---

## 5. Classic frameworks by firm and how they are drawn

### Takeaway
Origins are well documented on the firms' own sites: BCG's experience curve (1966–68) and growth-share matrix (1968–70); McKinsey's 7-S (late 1970s), GE–McKinsey nine-box (1970s) and three horizons (1990s); Bain's NPS (2003) and Elements of Value (2016, 30 elements in four tiers). How each is drawn is only partly documented in the sources retrieved; profit pools could not be verified at all in this session.

### Cited Findings

**BCG**

- [PRIMARY-FIRM][SNIPPET] Growth-share matrix: BCG's history page says it was a collaborative effort, first sketched by Alan Zakon and refined with colleagues, and popularised by founder Bruce Henderson in the 1970 essay "The Product Portfolio"; a BCG history page dates the matrix's creation to 1968. At its peak it was used by about half of Fortune 500 companies. — [BCG, "What Is the Growth Share Matrix?"](https://www.bcg.com/about/overview/our-history/growth-share-matrix) (direct fetch returned 403; details from search summary); [BCG Classics Revisited, 2014](https://www.bcg.com/publications/2014/growth-share-matrix-bcg-classics-revisited)
- [PRIMARY-FIRM][SNIPPET] Quadrants: cash cows (source of cash to reinvest), stars, question marks, and pets/dogs ("pets are unnecessary; they are evidence of failure to gain leadership"). — [BCG](https://www.bcg.com/about/overview/our-history/growth-share-matrix)
- [SNIPPET] Wikipedia dates the matrix's development to 1968–1970 and reports that several academic studies question whether using it helps businesses succeed. — [Wikipedia, Growth–share matrix](https://en.wikipedia.org/wiki/Growth%E2%80%93share_matrix)
- [PRIMARY-FIRM][SNIPPET] Experience curve: originated in a 1966 BCG cost analysis for a semiconductor manufacturer; the 1968 BCG text states the characteristic cost decline "is consistently 20-30% each time accumulated production is doubled", and that it depends on management forcing costs down. BCG's 2013 retrospective cites hard-disk drives at about 50% per doubling (1980–2002) and laser diodes at 40–45%. — [BCG, 1968 "The Experience Curve"](https://www.bcg.com/en-us/publications/1968/business-unit-strategy-growth-experience-curve); [BCG Classics Revisited: The Experience Curve, 2013](https://www.bcg.com/publications/2013/growth-business-unit-strategy-experience-curve-bcg-classics-revisited)

**McKinsey**

- [PRIMARY-FIRM][SNIPPET] McKinsey Quarterly's "Enduring Ideas" series catalogues the firm's classic frameworks, including the 7-S framework, the GE–McKinsey nine-box matrix and the three horizons of growth. — [McKinsey, Enduring Ideas](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-classic-mckinsey-frameworks-that-continue-to-inform-management-thinking) (fetch returned 503; details from search summary)
- [PRIMARY-FIRM][SNIPPET] 7-S: "introduced in the late 1970s to address the critical role of coordination, rather than structure, in organizational effectiveness"; featured in "In Search of Excellence" by former McKinsey consultants Thomas J. Peters and Robert H. Waterman. — [McKinsey, Enduring Ideas: The 7-S Framework](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/enduring-ideas-the-7-s-framework)
- [PRIMARY-FIRM][SNIPPET] Nine-box matrix (1970s): each business unit is plotted on two dimensions, the attractiveness of the relevant industry and the unit's competitive strength — a 3x3 grid. — [McKinsey, Enduring Ideas](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-classic-mckinsey-frameworks-that-continue-to-inform-management-thinking). The story that GE commissioned it from McKinsey comes from third-party sites only. — [Creately](https://creately.com/guides/mckinsey-frameworks/)
- [PRIMARY-FIRM][SNIPPET] Three horizons of growth (listed under the 1990s): "illustrates how to manage for current performance while maximizing future opportunities for growth". — [McKinsey, Enduring Ideas](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-classic-mckinsey-frameworks-that-continue-to-inform-management-thinking)
- [PRIMARY-DECK] MECE-style structuring in practice: the USPS deck splits the problem into "REVENUE TRENDS" (Volume, Price) and "COST TRENDS" (USO obligation/fixed cost base, Workforce costs/cost per hour), then sorts solutions into "Actions within Postal Service control" versus "Fundamental Change", the latter into "Non-legislative" versus "Legislative", and options into five lever columns with ID codes. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)

**Bain**

- [SNIPPET] Net Promoter Score: introduced by Frederick Reichheld in "The One Number You Need to Grow", Harvard Business Review, December 2003. One question on a 0–10 scale; promoters 9–10, passives 7–8, detractors 0–6; NPS = % promoters − % detractors, ranging from −100 to +100. Reichheld, Bain & Company and Satmetrix co-own the NPS trademark. — [Wikipedia, Net promoter score](https://en.wikipedia.org/wiki/Net_promoter_score)
- [PRIMARY-FIRM][SNIPPET] Bain states NPS is used by two-thirds of the Fortune 1000 and has added "earned growth" as an accounting-based complement. — [Bain, Net Promoter 3.0](https://www.bain.com/insights/net-promoter-3-0/). Critique: Gallup argues a single question gives managers too little to act on. — [Gallup Business Journal](https://news.gallup.com/businessjournal/25822/popular-idea-thats-dead-wrong.aspx)
- [PRIMARY-FIRM][SNIPPET] Elements of Value: 30 elements in four categories — functional, emotional, life changing, social impact — arranged as a pyramid with functional at the base and social impact at the peak, with roots in Maslow's hierarchy of needs. Bain claims companies scoring high on four or more elements averaged 13% growth and that value delivered correlates with NPS. — [Bain, The Elements of Value (HBR)](https://www.bain.com/insights/the-elements-of-value-hbr/); [Bain video](https://www.bain.com/insights/elements-of-value-founder-instinct-to-innovation-playbook-video/)

### Inferences
- Drawing rules that follow from the definitions above: growth-share matrix = 2x2 with four named quadrants and business units as plotted items; nine-box = 3x3 grid, industry attractiveness × competitive strength; three horizons = three sequenced bands for current, emerging and future businesses; NPS = a 0–10 scale split into three bands with a subtraction; Elements of Value = four-tier pyramid, widest tier functional.
- The experience curve's "constant % decline per doubling" implies a straight line on log–log axes of unit cost versus accumulated production; that drawing convention is not stated in the retrieved snippets.

### Gaps
- **Profit pools (Bain; Gadiesh and Gilbert, HBR 1998): not verified.** My searches returned nothing; the attribution and the usual drawing (value-chain activities as blocks whose width is share of industry revenue and height is operating margin) come from memory only and must be checked against HBR/Bain before use.
- Growth-share matrix axis definitions (market growth rate vs relative market share), the convention of sizing bubbles by revenue and the reversed/log share axis were not confirmed from a fetched source; bcg.com blocked the fetch.
- The seven S's by name and the hub-and-spoke drawing with "shared values" at the centre, and the three-horizons curve drawing (value vs time), were not retrieved because mckinsey.com returned 503.
- Dates and authorship of the three-horizons framework (commonly tied to the 1999 book "The Alchemy of Growth") and of "MECE"/issue trees (commonly tied to Barbara Minto at McKinsey) were not sourced in this session.
- Exact publication year of Elements of Value (believed HBR, September 2016) was not confirmed from the fetched material.

---

## 6. Tools used to build the slides and how they shape the look

### Takeaway
think-cell, a PowerPoint add-in founded in Berlin in 2002, is the documented dominant charting tool in consulting, and its built-in chart types and annotations (waterfall, Mekko, CAGR and difference arrows, connectors) coincide with the "consulting look". McKinsey also runs an in-house Visual Graphics & Media production team. Evidence on BCG's and Bain's internal tooling and on Mekko Graphics' history is thin.

### Cited Findings
- [VENDOR][SNIPPET] think-cell Software GmbH was founded in Berlin in April 2002 by Markus Hannebauer and Arno Schödl (with two further co-founders) as a Fraunhofer spin-off. — [think-cell, About](https://think-cell.com/en/company/about); [Wikipedia, Think-cell](https://en.wikipedia.org/wiki/Think-cell)
- [VENDOR][SNIPPET] Adoption claims differ by date: an early company page says all of the top 10 global consulting firms rely on think-cell; investor Cinven says 8 of the 10 top global consulting firms. User counts reported by the company: 225,000 professionals at 4,600+ companies (2012) and 850,000 at 20,000+ companies (2021). — [think-cell news 2012](https://www.think-cell.com/en/company/news/2012-10-05); [think-cell news 2021](https://think-cell.com/en/company/news/2021-05-10); [Cinven](https://cinven.com/where/investments/think-cell)
- [VENDOR] think-cell's annotation set — level/total difference arrows with percentage or absolute bubbles, CAGR arrows computed from column totals, per-series CAGR labels, value lines defaulting to the mean, 100% indicators, series and universal connectors — is generated automatically from the datasheet and updates with the data. — [think-cell manual, chart annotations](https://www.thinkcell.com/en/resources/manual/chartdecorations)
- [VENDOR][SNIPPET] think-cell chart types include waterfall ("bridge") with subtotals and Mekko in two variants (%-axis and units), with handling for an "Other" series. — [think-cell manual, waterfall](https://www.think-cell.com/en/resources/manual/waterfall); [think-cell manual, Mekko](https://think-cell.com/ko/resources/manual/mekko)
- [VENDOR][SNIPPET] Mekko Graphics markets itself to strategy consultants and private equity firms ("over 15 years experience" as of a 2013 presentation) and is the cited source for the "Bar Mekko" (variable width and variable height bars). — [Mekko Graphics on SlideShare](https://es.slideshare.net/MekkoGraphics/marketing-highlights-23588443); [Wikipedia mirror, Marimekko chart](https://ipfs.ssi.eecc.de/ipns/en.wikipedia-on-ipfs.org/wiki/Marimekko)
- [SNIPPET] The Marimekko chart is named after the Finnish textile company; its statistical ancestor is the mosaic plot (Hartigan and Kleiner 1981; earliest known display Georg von Mayr 1877). — [Domo](https://www.domo.com/learn/charts/marimekko-chart); [Wikipedia, Mosaic plot](https://en.wikipedia.org/wiki/Mosaic_plot)
- [PRIMARY-FIRM][SNIPPET] McKinsey has a global "Visual Graphics & Media" team that produces presentation materials for consultants worldwide, with roles such as "Business Presentation Specialist" based in Bengaluru and Chennai. — [McKinsey careers, Visual Graphics & Media](https://www.mckinsey.com/careers/internal-roles/capabilities-and-roles/visual-graphics-and-media); [McKinsey job posting](https://www.mckinsey.com/careers/search-jobs/jobs/businesspresentationspecialisttraineefixedtermcontract-106375)
- [PRIMARY-DECK] The 2010 McKinsey deck shows a uniform template (tracker, title, units line, footnote block, "SOURCE:", "McKinsey & Company | n") applied to every page, and hand-placed annotation text boxes for growth rates and differences. — [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)

### Inferences
- Because one tool supplies the same waterfall, Mekko, CAGR-arrow and difference-arrow objects to most consulting firms, the charts of the three firms look alike structurally and differ mainly in template colours and fonts. A generator can therefore model a single chart grammar (think-cell's) and vary only the theme.
- Centralised production teams plus a locked template explain the high consistency of footers, title positions and label formats in the primary deck; a generator should enforce these as hard layout constraints, not stylistic suggestions.

### Gaps
- No source was found tying Mekko Graphics or the Marimekko chart's business use to Bain specifically; a search for that link returned nothing. The widely repeated claim that the Mekko is a "Bain chart" is unverified here.
- No reliable source found on BCG's or Bain's internal PowerPoint add-ins or production/design teams.
- Whether any of the three firms mandates think-cell is not confirmed beyond vendor and investor marketing statements; the "top 10 consulting firms" figures are marketing claims and conflict (10 of 10 versus 8 of 10).
