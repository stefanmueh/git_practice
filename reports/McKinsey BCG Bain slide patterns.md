# Three firms share one slide grammar

McKinsey, BCG and Bain build decks the same way: the answer comes first, the argument is a pyramid of sentence-form claims, and every slide is a small proof whose title states the conclusion and whose body shows only the evidence for it. That much is well supported, but the evidence base is lopsided. Only **two real McKinsey decks (both for the US Postal Service, 2010)** were read in the underlying research; **no BCG or Bain client deck was opened**, the books by Minto, Zelazny and Rasiel were reached only through summaries, and none of the three firms publishes a slide style guide. The numeric "rules" everyone quotes (15-word titles, one exhibit per slide, an executive summary up front) come from training blogs run by ex-consultants, and the real McKinsey decks break several of them. Visual differences between the firms are smaller and less documented than folklore says: the rebrands are verified, while slide-level typefaces, hex colours, BCG's left panel and Bain's Marimekko habit are not. For an AI skill aimed at C-level readers, the transferable asset is the logic and its tests, which can be encoded and checked mechanically. The main risk is the model's own default register: fluent consulting jargon, over-full slides and invented numbers are exactly what critics and ex-consultants name as the failure mode of AI-made decks. Creativity in this genre sits in the argument and the framing, and the skill should carry its own brand-neutral look and copy no firm's trade dress.

## How far each claim can be trusted

The research notes grade every finding, and the report keeps those grades. The table shows what each tier contains, so later sections can refer to it briefly.

| Evidence tier | What it covers | How to treat it |
|---|---|---|
| Real decks read directly | McKinsey "USPS Future Business Model" (39 pages) and "Envisioning America's Future Postal Service" (25 pages), both 2 March 2010 | Verified practice, but one firm, one client, one year, a public-sector audience and a 2010 template. Layout was inferred from extracted text, not rendered pages |
| Firm and agency sources | Wolff Olins and Red Dot on McKinsey's 2019 identity; trade press on BCG's 2018 rebrand; firm pages on classic frameworks; press on AI tools | Verified for brand-level facts. Several firm pages failed to load and were read only as search snippets |
| Books via summaries | Minto (pyramid, SCQA), Zelazny (chart choice), Rasiel (elevator test, one message per chart), Conn and McLean (seven steps) | The ideas are attributed correctly, but exact wording was not checked against the books |
| Training blogs and vendors | Slideworks, Deckary, StrategyU, Consultport, SlideSpeak, Umbrex, forums | Practitioner opinion with a commercial interest. Source of nearly every numeric rule and nearly every firm-to-firm contrast |
| Not found at all | A BCG or Bain primary deck; any firm style guide; partner "red pen", "overnight test" and "airplane test" by name; a documented move to shorter or web-based deliverables | Unverified. Stated as gaps below |

## One method under three vocabularies: answer first, then a pyramid, then proof

### The pyramid gives the deck its skeleton

Minto's Pyramid Principle puts a **single governing thought** on top, stated as a complete assertion and not a topic ("We should exit the European market within 18 months", not "this report covers Q3 performance"), supported by a **key line of three to five mutually exclusive, collectively exhaustive arguments**, each resting on evidence ([book summary](https://prule.github.io/pauls-blog/page/booksummaries/the-pyramid-principle/)). Two tests hold it together. Vertically, asking "so what?" of any group must produce the statement above it, and asking "why?" of any statement must be answered by the group below. Horizontally, a group is either a deductive chain or an inductive set of parallel points, and the inductive form is preferred because a chain breaks when one link is challenged ([book summary](https://prule.github.io/pauls-blog/page/booksummaries/the-pyramid-principle/)). The summary also warns that the pyramid built bottom-up while thinking is not the order of presentation. These points rest on summaries of the book; the canonical "three rules" wording, the four logical orders and the "rule of three" were not checked against Minto's text.

The mapping onto a deck is an inference by the researchers, though a natural one: governing thought becomes the executive summary headline, the key line becomes sections, each action title is a node and each slide body is the level beneath it. The McKinsey USPS deck shows the structure in practice. Its contents page lists four sections, and inside "Addressing the challenge" a parent slide introduces numbered levers, each detail slide repeats its number in the title, and a closing slide restates the result ([USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)). One trap for anyone encoding this: Minto's "vertical" and "horizontal" describe relations between and within pyramid levels, while training blogs reuse the words for within-slide and across-slide flow ([MConsultingPrep](https://mconsultingprep.com/how-consultants-make-mbb-slides)). A skill should define both meanings explicitly.

### SCR frames the story, and real decks rarely label it

SCQA (situation, complication, question, answer) is Minto's structure for the introduction that leads to the governing thought. SCR is the consulting shorthand that leaves the question implicit and calls the answer the resolution, which is "where the pyramid begins" ([book summary](https://prule.github.io/pauls-blog/page/booksummaries/the-pyramid-principle/)). Slideworks, written by ex-McKinsey and ex-BCG consultants, says executive summaries at all three firms "usually follow" SCR ([Slideworks](https://slideworks.io/resources/how-to-use-McKinseys-scr-framework-with-examples)). That is a training-blog claim about all three firms, verified against none of them directly.

The USPS deck does follow an unlabelled SCR: recent context and a base case that ends in "a loss of $33 billion and cumulative losses of $238 billion by 2020", then the resolution. But situation and complication take **17 of 39 pages, about 44%**, which contradicts the blog advice to spend most of the space on the solution. The researchers' reading is that a public, politically sensitive fact base needs more proof of the problem than a board recommendation does. For a C-level deck where the client already owns the question, SCR is the default and SCQA is for cases where the question itself is in dispute.

### The storyline is written before any slide exists

The working sequence is described consistently, though only by blogs and alumni books: define the problem, break it into an issue or hypothesis tree, prioritise, draft an early answer, write a **dot-dash outline** (dots are top-level messages, dashes are supporting facts and exhibits), build a **ghost deck** of real titles over sketched exhibits at roughly "20% complete", then run the analysis and revise ([Working with McKinsey blog](https://workingwithmckinsey.blogspot.com/2013/07/McKinsey-presentations-ghost-decks.html); [Slideworks](https://slideworks.io/resources/mckinsey-problem-solving-process)). The ghost deck answers four questions: should the storyline change, what content supports it, what do we already have, and what is missing. No verbatim dot-dash example was found, and "storyboard" versus "ghost deck" has no authoritative distinction.

Firm differences here are vocabulary. Bain says "answer first", McKinsey alumni say "initial hypothesis" or "Day 1 answer", BCG is called "hypothesis-driven", and a Bain-affiliated forum commenter describes answer-first as the same thing under another name ([PrepLounge](https://www.preplounge.com/consulting-forum/bain-answer-first-and-chart-reading-approach-22295)). These sources are interview-prep sites and forums talking mostly about case interviews, not client decks. The phrase "Day 1 answer" was not confirmed in a McKinsey primary source. For encoding a method, the three firms are one school.

### The executive summary is standard in training material and absent from both real decks

Blogs describe the executive summary as one text-only slide, sometimes two, placed right after the title page, with each section's takeaway as a bold sentence and the proving facts as bullets beneath, so that reading only the bold lines gives the whole story ([Slideworks](https://slideworks.io/resources/how-to-write-executive-summary)). The canonical architecture follows: title, executive summary, contents repeated as a section tracker, body sections in SCR order, recommendation and next steps, appendix. Slideworks says the body "often contains 50+ slides" and the appendix can be longer still ([Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)).

**Neither McKinsey USPS deck has an executive summary.** The 39-page deck opens title, contents, first content slide, and repeats the contents page four times as a tracker. The 25-page conference deck opens with "Today's discussion" and ends with a "Closing perspective" slide that synthesises the answer ([conference deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-march-2nd-presentation2.pdf)). Neither public version has a next-steps slide or an appendix, so those elements rest on blogs alone. The researchers infer that live-presented decks swap the front summary for an agenda plus a closing synthesis, while read-ahead documents front-load it. No verbatim executive summary from any of the three firms was captured, and no source gives a typical word count.

The USPS deck also supplies a reusable resolution pattern the blogs do not name: a **gap-closing arc** that runs baseline gap, contribution of each lever, remaining gap, then bigger moves, with an option explicitly considered and rejected ("Privatization: An unlikely option for USPS"), which shows the option set was exhaustive.

## The slide as a proof: titles, anatomy, archetypes and charts

### Action titles are the best-evidenced convention, and the 15-word rule is the weakest part of it

An action title is a complete sentence stating the slide's conclusion. Blog rules add: at most two lines and about 15 words, active voice, specific and quantified, a result and not a description of process, never a shrunk font, and if the message will not fit the slide holds two messages and must be split ([Slideworks](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey)). The same source gives before-and-after pairs, such as "Supply chain processes can be optimized" becoming "Optimize supply chain processes to reduce costs by 20%", and "We interviewed experts and key internal stakeholders…" becoming "8 potential high-impact cost reduction levers identified".

The McKinsey deck confirms the core and loosens the edges. Its analytical titles are full declarative sentences on at most two lines, in sentence case with no full stop: "USPS is experiencing unprecedented losses"; "Retiree Health Benefit funding requirements are a significant burden, equal to 12% of total revenue in 2010"; "Recent reductions in workforce usage have been significant, but pieces per FTE still declined in 2009" ([USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)). Read in order they make a complete argument, so the titles-only test passes. But titles run from **roughly 5 to 22 words**, so two lines is the real constraint and 15 words a heuristic. Numbers appear when the point is a magnitude and are absent when the point is a direction or mechanism. Titles joined by "but" or "driven by" are common, which contradicts Deckary's rule that an "and" in the title means two slides ([Deckary](https://deckary.com/blog/consulting-slide-standards)). And a minority of slides carry plain topic titles: "Pricing opportunities for USPS", "Definition of non-legislative and legislative change". The companion conference deck uses a third form, "Topic: message", as in "Workforce costs: Continue to rise faster than inflation". Title practice at BCG and Bain was not checked against any real deck.

### A fixed anatomy carries the proof

The USPS deck shows three zones on every content slide. The header holds a short section label above the title that matches the contents page ("Base Case: Volume Declines"). The body holds an exhibit with its own descriptive chart title and a units line in words beneath it ("Net profit/loss / $ billions"), often with the chart on the left and a titled column of three or four interpretive bullets on the right. The footer runs "Note:", then numbered footnotes, then a capitalised "SOURCE:" line with semicolon-separated sources at bottom left, and firm name and page number at bottom right. Purely conceptual slides carry no source line ([USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf)).

The title-to-body link holds literally. The title "Losses have been driven by volume declines, RHB pre-funding requirements and limitations on cost savings" sits over a waterfall whose bars are exactly those drivers. A two-clause title gets a two-chart body. The title's numbers reappear as highlighted end labels. Slideworks states the rule as "there should be nothing in the action title that's not in the slide body" ([Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)).

Two blog rules are stricter than the deck. "One exhibit per slide" fails: McKinsey uses two or three small charts where they jointly prove one sentence. And the bottom "kicker" or takeaway banner is not universal: the deck uses right-hand columns and a conclusion box in the centre of a four-box layout. The draft stickers that blogs list ("Preliminary", "Indicative", "Illustrative") do not appear in this final public deck, which fits their described purpose of flagging non-final content ([Consultport](https://consultport.com/for-consultants/consulting-presentation-checklist-make-sure-to-include-these-7-elements/)). Exact font sizes, margins and grids were not found for any firm.

### A small set of archetypes recurs, and only some are verified

| Status | Archetypes | Source |
|---|---|---|
| Seen in a real McKinsey deck | Contents page reused as section tracker; chart plus text column; waterfall with callouts under specific bars; line chart with labels at the line ends; stacked column with totals and a difference label; small multiples; four boxes around a central conclusion; scenario lines with a labelled gap; definition table; grid of coded options (R1–R3, P1–P3); funnel that screens ideas and lists reasons for rejection; lever table with impact totals | [USPS deck](https://webarchive.library.unt.edu/web/20130218161601/http://about.usps.com/future-postal-service/mckinsey-usps-future-bus-model2.pdf) |
| Training-site catalogue | Big number; chart with insight callout; two-column comparison (from–to); three pillars; process flow of four or five steps; 2x2 grid; Harvey ball scorecard; quote plus evidence; timeline; dashboard; three-column executive summary | [StrategyU](https://strategyu.co/slide-layouts) |
| No citable layout description found | Issue or driver tree, Gantt, chevrons, heat map, bubble chart, value chain, maturity model, case-study box, option evaluation table | Flagged as a gap by the researchers |

Archetype frequency by firm is unknown, because no BCG or Bain deck was examined.

### Chart choice follows the message, and one tool explains why the charts look alike

Gene Zelazny, McKinsey's long-time director of visual communications, set the method as reported by a magazine summary of his book: decide the message, identify which of five comparisons it implies (component, item, time series, frequency distribution, correlation), then pick one of five forms (pie, bar, column, line, dot). He treats the pie as the "least practical" form, to be under 5% of charts, with column and line together about half and bar about a quarter ([Selling Power](https://www.sellingpower.com/2010/01/13/1932/a-primer-on-charts)). The book itself was not readable, so his rules on sorting, gridlines and legends are not quoted here.

The house conventions on top are visible in the McKinsey deck: values printed on bars with no value axis, series named at the line with no legend box, totals above stacks, one decimal for billions and whole percents, a tilde for estimates, accounting brackets for negatives, growth written as "+1.5% p.a." with a footnote, a difference label between two columns, an "Actual | Forecast" divider and reference lines labelled in words. These coincide feature for feature with think-cell's annotation set of difference arrows, CAGR arrows, value lines and connectors ([think-cell manual](https://www.thinkcell.com/en/resources/manual/chartdecorations)). The researchers infer that a shared tool is why the three firms' charts look structurally alike. Whether any firm mandates think-cell is not confirmed: the vendor's "all top 10 consulting firms" and an investor's "8 of 10" are marketing figures that disagree ([Cinven](https://cinven.com/where/investments/think-cell)).

### Classic frameworks were built to force decisions

The origins are documented on the firms' own pages, mostly via snippets: BCG's experience curve (1966–68) and growth-share matrix (1968–70); McKinsey's 7-S (late 1970s), nine-box matrix and three horizons ([McKinsey](https://www.mckinsey.com/capabilities/people-and-organization/our-insights/enduring-ideas-the-7-s-framework)); Bain's Net Promoter Score (2003) and the 30-element, four-tier Elements of Value ([Bain](https://www.bain.com/insights/the-elements-of-value-hbr/)). How each is drawn was only partly retrieved, and **Bain's profit pools could not be verified at all**. The point that matters for a generator is the one StrategyU makes about the growth-share matrix: it "was never meant to be a classification exercise", it was a tool for deciding where to invest and divest ([StrategyU](https://strategyu.co/bcg-growth-share-matrix)). BCG itself said in 2014 that the matrix needed updating ([BCG](https://www.bcg.com/publications/2014/growth-share-matrix-bcg-classics-revisited)). A framework that sorts items into boxes without producing a decision is decoration.

## Visual differences are narrower, and less documented, than folklore claims

Slideworks' own summary is that principles are "nearly identical" across the three firms, with differences mainly in design ([Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)). The researchers judge that more reliable than the tidy three-way contrasts sold by template vendors, who have an incentive to sharpen differences.

| | Verified from agency, award or trade sources | Single secondary source or unverified |
|---|---|---|
| **McKinsey** | 2019 identity by Wolff Olins, built on "high contrast": custom serif Bower against sans-serif Theinhardt, and "McKinsey deep blue" on white "to cut through visual clutter". Data-visualisation and photography systems exist, with no rules published ([Wolff Olins](https://wolffolins.com/work/mckinsey); [Red Dot](https://www.red-dot.org/project/mckinsey-company-40709)) | Working template uses Georgia titles and Arial body (Slideworks only). No hex values found. A typeface called "McKinsey Sans" is unconfirmed. Cyan or electric-blue accents unconfirmed. Pre-2019 slide template undocumented |
| **BCG** | November 2018 rebrand by Carbone Smolan: connected-letter sans logotype, "The" dropped, science-styled generative art in azure, green and yellow, poorly received by designers ([Consulting.us](https://www.consulting.us/news/1367/boston-consulting-group-rebrands-to-tech-y-logo-drops-the)). Proprietary Henderson Serif and Sans family, Baskerville-based ([ZeCraft](https://www.zecraft.com/?p=801)) | Working-deck font disputed: Trebuchet MS (Slideworks) versus Arial or Helvetica (Deckary). Two vendor "BCG greens" (#177B57, #009639) that do not match. Green titles rest on an unauthenticated Scribd document. Left-panel layout and "most iconographic" not confirmed by any source. Henderson's designer and date unknown |
| **Bain** | Nothing from an agency or the firm. Published report exhibits carry source lines and rounding notes ([Bain](https://www.bain.com/insights/topics/global-private-equity-report/)) | "Red and black" palette (Slideworks). Red #cc0000 and an "ADAPT design system" attribution come from an unofficial template site and are unverified. Typeface unknown. Marimekko as a Bain signature: two targeted searches found no source. "Bain is the densest" is contradicted by Deckary, which calls Bain balanced and clean |

The "feel" contrast (McKinsey text-led and logical, BCG most visual, Bain in between) rests on one vendor blog and one forum thread that returned an error and was read as a snippet ([Deckary](https://deckary.com/blog/bcg-presentation-style)). Another snippet says BCG uses "little use of colors". Treat the characterisation as moderately consistent for McKinsey and BCG and contested for Bain.

What is consistently attested, though only in secondary sources, is the shared visual discipline: an invisible grid with title and footer in fixed positions, one or two font families, a restricted palette with grey for context and one accent for the point, a constant meaning for each colour, white space in place of boxes, no decoration or animation, and charts stripped to data and labels ([Deckary](https://deckary.com/blog/consulting-slide-standards); [Slideworks](https://slideworks.io/resources/how-mckinsey-consultants-make-presentations)). There is also a two-tier pattern: bespoke typefaces, photography and generative art live in published and marketing material, while working decks run on system fonts and may carry the client's branding. The portability explanation for that split is the researchers' inference. Photography on slides, divider treatment and published-report exhibit styling were not inspected first-hand for any firm.

## Where the rules bend, what critics say, and how quality is checked

### Real decks diverge from the cited rules in six places

| Commonly cited rule | What the real McKinsey decks show |
|---|---|
| Every title is an action title | Topic titles on option-inventory and definition slides; "Topic: message" titles in the conference deck |
| Titles under 15 words | About 5 to 22 words; two lines is the binding limit |
| One exhibit per slide | Two or three charts where they jointly prove one sentence |
| Executive summary right after the title | Neither deck has one; one closes with a synthesis slide instead |
| Spend most space on the solution | Situation and complication take about 44% of the 39-page deck |
| A kicker box at the bottom | Right-hand interpretation columns and centre conclusion boxes instead |

These are divergences in one firm's 2010 public-sector work. They show the blog rules are strong defaults, not laws. They do not show what BCG or Bain do.

### The strongest criticisms target slide reasoning in general

Tufte's charge, quoted on his own site, is that PowerPoint "suffocates evidence and thought with bullet points", and the Columbia Accident Investigation Board found that a senior manager could read the Boeing foam-strike slide without realising it described a life-threatening situation, because the key finding was buried in sub-headings ([Tufte](https://www.edwardtufte.com/notebook/the-columbia-evidence/)). Tufte is contested: critics such as Don Norman argue the fault lies with the author, not the tool ([Norman](https://jnd.org/in-defense-of-powerpoint/)). Bezos's version is that "the narrative structure of a good memo forces better thought", because bullets let items sit side by side without stating how they relate ([CNBC](https://www.cnbc.com/2018/04/23/what-jeff-bezos-learned-from-requiring-6-page-memos-at-amazon.html)). A third line of criticism is the "slideument": a hybrid of slide and document that does neither job well, since dense slides force an audience to split attention between reading and listening ([Storytelling with Data](https://www.storytellingwithdata.com/blog/pre-reads-and-presentations-are-not-the-same)). Consulting decks are deliberately built to be read without a presenter, which is why titles carry so much weight and why the hybrid charge sticks when they are projected.

Consulting-specific criticism (jargon, forced 2x2s, padding, decks that perform expertise) is blog and opinion level. "False precision" and "conclusions unsupported by the evidence shown" were not found as named criticisms in a citable source. The newest criticism is aimed squarely at AI: "workslop", content that "masquerades as good work, but lacks the substance to meaningfully advance a given task" ([Fortune](https://fortune.com/2025/09/23/ai-workslop-workshop-workplace-communication/)), and "trendslop", models gravitating to the same consulting jargon ([Fortune](https://fortune.com/2026/04/10/what-is-trendslop-llm-hidden-bias-bad-advice-workplace-consultants/)).

### The documented quality checks are author-run tests

The well-evidenced checks are the titles-only read-through, the "so what?" test applied to every element, Rasiel's 30-second elevator test ([Shortform summary](https://shortform.com/summary/the-mckinsey-way-summary-ethan-rasiel)), MECE on every grouping, a 60-second-per-slide rule that Deckary attributes to McKinsey training, and proofreading in separate passes: structure first, then language, then visual hygiene ([Consultant's Mind](https://www.consultantsmind.com/2015/08/22/consultants-are-serious-proof-readers/)). Slideworks adds four title tests, including "could a reader act on the title alone?". The titles-only test exists because, as Deckary puts it, a senior reader may flip through a 50-page deck in five minutes.

**Partner "red pen" markups, the "overnight test" and the "airplane test" were not confirmed by any source** and should be treated as folklore. The claim that "a McKinsey partner cuts ten slides for every one that survives" is an unverified blog line. No source documents a firm convention for tying out numbers across slides; the researchers recommend it as a logical extension, not a reported practice. No written quality checklist from BCG or Bain was found.

### The firms already automate drafting and review

McKinsey's Lilli lets staff create slides from prompts and includes a "Tone of Voice" checker ([Fortune/Bloomberg](https://fortune.com/2025/06/02/mckinsey-ai-consulting-powerpoints-proposal-technology/)). BCG's Deckster is a slide editor **trained on 800 to 900 templates** with a "review this" feature that grades junior consultants' slides against best practice ([Business Insider via AOL](https://www.aol.com/news/inside-ai-boom-thats-transforming-094401885.html)). Bain's Sage is a chat platform, and no Bain slide-specific tool was named. The proven pattern is therefore constrained layouts plus an automated review step, not free-form generation.

An ex-McKinsey author lists how AI decks fall short: "AI optimizes for the average, so it produces the generic", it "skips the strategic thinking and jumps straight to slides", "overfills slides", "hallucinates numbers and conclusions" and "writes fluff, not insight" ([Slideworks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)). These are the classic human faults, so one checklist serves both. No source gives error rates for the firms' tools, and no reliable source documents a 2020–2026 shift to shorter or web-based deliverables.

## What an AI skill should encode for a C-level audience

### Design stance: borrow the logic, adapt the density, own the look

Three choices follow from the evidence, and each is a judgement of this report, not a documented firm rule.

First, **learn the principles and copy no firm's branding**. The method (answer first, pyramid, action titles, proof per slide, sourced exhibits) is common property described in published books. The trade dress is not: firm names, logos, proprietary typefaces such as Bower and Henderson, and signature colour treatments belong to their owners, and the vendor hex values are unverified in any case. The skill should use the professional services firm's own brand, or a neutral system with one accent hue, a grey ramp and a title-face decision of its own.

Second, **the C-level brief departs from documented consulting practice on length and density**, and the skill should say so. The sources describe bodies of 50 slides or more and slides denser than design experts recommend. A short, low-density deck for executives draws instead on the Tufte, Bezos and Storytelling with Data critiques and on the leave-behind versus live distinction. The pyramid makes this cheap: the top two levels become the main deck and everything else moves to an appendix. No source gives authoritative word counts or slide counts for either mode, so the thresholds marked "setting" below are proposed defaults for the firm to tune.

Third, **creativity belongs in the argument**. The research found thin, mostly inferential evidence on what makes a deck memorable, and no partner interviews on the subject. What the sources do support is that memorability comes from a specific, non-obvious, decision-forcing message, and that the frameworks that became iconic compressed one decision onto one page. The practical test, derived from Umbrex and Slideworks, is whether a title, framework or chart could be dropped unchanged into another client's deck. If it could, it is generic.

### Encodable rules

**Stage 1: argument before slides**

| # | Rule | Basis |
|---|---|---|
| 1 | Establish audience, decision required and delivery mode (live or read-ahead) before anything else | Slideworks on what humans must own; Duarte and Storytelling with Data on mode |
| 2 | Write the governing thought as one assertion that names an action. Reject a topic | Minto via summary |
| 3 | Support it with 3–5 key-line arguments that do not overlap and leave no gap | Minto via summary |
| 4 | Frame with SCR. Use SCQA only when the question itself is contested. Keep situation brief for a client who owns the problem | Minto via summary; researchers' inference |
| 5 | Produce a ghost deck first: the full title sequence with a one-line note on the evidence each needs. Run the titles-only test and get approval before building any body | Ghost-deck practice (blogs); titles-only test |
| 6 | Hold a 30-second spoken version of the answer | Rasiel via summary |
| 7 | Show the options considered and why the losers lost | USPS deck |

**Stage 2: each slide**

| # | Rule | Basis |
|---|---|---|
| 8 | One message per slide, stated in a full-sentence title, sentence case, no full stop | USPS deck; Rasiel via summary |
| 9 | Title fits two lines at fixed size. Aim for 15 words or fewer. Never shrink the font; split the slide | Two lines verified; 15 words is blog heuristic |
| 10 | Put the number in the title when the point is a magnitude | USPS deck |
| 11 | Allow "X, but Y" and "X, driven by Y" where the clauses form one claim. Split unrelated claims | USPS deck, against Deckary's stricter rule |
| 12 | Topic titles only on agenda, definition and option-inventory slides | USPS deck |
| 13 | Every number and clause in the title must be visible in the body. Every body element must help prove the title | USPS deck; Slideworks |
| 14 | Add an interpretation element (side column or conclusion box) only when it says something the title does not | USPS deck; think-cell note on title–body repetition |
| 15 | Fixed zones: optional section label, title, body, then note, footnotes, source line and page number | USPS deck |
| 16 | Use stickers such as "Preliminary" or "Illustrative" only when the content is in fact so | Blogs; consistent with USPS deck |

**Stage 3: charts and visuals**

| # | Rule | Basis |
|---|---|---|
| 17 | Choose the chart from the message: component, item, time series, distribution or correlation. Require a reason for a pie | Zelazny via summary |
| 18 | Label directly. No legend box where a label will do. Values on bars. Units in words under the chart title | USPS deck |
| 19 | Grey for context, one accent for the point, each colour's meaning constant through the deck. Keep positive and negative colours separate from the brand accent | Secondary sources |
| 20 | Round consistently, mark estimates with a tilde, annotate growth and differences on the chart, divide actual from forecast | USPS deck |
| 21 | A source line for every quantitative exhibit. Every figure traces to material the user supplied or a cited source. Where data is missing, leave a marked placeholder and never invent a number | USPS deck; Slideworks on AI hallucination |
| 22 | No decoration: no clip art, stock photos, 3D or animation. A visual metaphor must encode the logic | Deckary; researchers' inference |
| 23 | Use a framework only if it yields a decision | StrategyU and BCG on the growth-share matrix |
| 24 | Draw layouts from a constrained archetype library and fixed grid | Deckster's template-bound design; shared grid discipline |

**Stage 4: C-level adaptations (proposed settings)**

| # | Rule | Basis |
|---|---|---|
| 25 | Executive summary on one slide: the answer first, bold sentences equal to the key line, one or two proving facts under each. For a live session, an agenda plus closing synthesis is an accepted alternative | Slideworks; conference deck |
| 26 | Main deck carries only the governing thought and key line. Setting: about 8–15 slides. Method, assumptions and backup go to an appendix | Report's proposal; 80/20 inference in notes |
| 27 | Low density. Setting: one exhibit and at most three or four supporting points per slide, absorbed in seconds and explained in under 60 | Deckary's 60-second rule; Storytelling with Data |
| 28 | The single most decision-relevant risk or caveat sits in a title or first-level text, never in a sub-bullet or footnote | Tufte and the Columbia board |
| 29 | State connective logic ("because", "therefore", "despite"). The argument must survive being rewritten as one page of prose | Bezos; researchers' inference |
| 30 | Plain language. Treat consulting jargon and filler phrases as defects to remove | Consultant's Mind; trendslop reporting |
| 31 | Recommendations are numbered, begin with a verb, and carry owner, timing and quantified benefit | Slideworks |
| 32 | The firm's own or a neutral visual identity. No MBB names, logos, typefaces or signature colour treatments | Report's stance |

### Critique checklist

Run the passes in order and separately, as the proofreading source advises: storyline, then slide logic, then evidence, then hygiene.

| Pass | Question |
|---|---|
| **1. Answer and storyline** | Can the recommendation be said in 30 seconds? |
| | Is the governing thought an arguable assertion with an action, or a topic in disguise? |
| | Does the first content slide give the answer? |
| | Do the titles alone, read in order, make the full case with no jump and no repeat? |
| | Are the key-line arguments free of overlap and gaps? |
| | Could an executive decide from the main deck alone, with the rest in the appendix? |
| | Does it survive a one-page prose rewrite with the connectives written out? |
| **2. Slide logic** | Does each slide carry one message? |
| | Could a reader act on the title alone? |
| | Is every number and clause of the title visible in the body? |
| | Does every body element answer "why should I believe the title?" |
| | Is any title generic, obvious, passive or a description of process? |
| | Is the biggest risk or caveat at title level? |
| **3. Evidence** | Does every number trace to a supplied or cited source? |
| | Does every quantitative exhibit have a source line and units? |
| | Do figures that appear twice match in value, rounding and base year, and do totals sum? (proposed check, not a documented firm practice) |
| | Does each framework produce a decision? |
| | Is each estimate or illustration marked as such? |
| **4. C-level fit** | Is the main deck within the length setting? |
| | Can each slide be absorbed in seconds and explained in a minute? |
| | Is there any jargon, filler or vague quantifier ("significant growth")? |
| | Could any title, chart or framework be dropped into another client's deck unchanged? |
| | Does the ask name owners, timing and benefit? |
| **5. Hygiene and brand** | Do title, footer and page number hold fixed positions? |
| | At most two font families and one accent colour with consistent meaning? |
| | Any decoration that carries no information? |
| | Are list items parallel and free of typos? |
| | Is the deck free of any firm's logo, typeface or signature styling? |

## Conclusion

The research shifts the picture in one useful way: what makes these decks work is a set of checkable relations (title to body, title to title, claim to source), not a look. That is good news for a skill, because relations can be tested by a second pass, while the look of each firm turns out to be the least documented and least transferable part. The same evidence argues for restraint in what the skill claims. Rules drawn from one firm's 2010 public-sector decks and a handful of vendor blogs are defaults to tune against the professional services firm's own best work, and the length and density settings for executives are this report's proposals.

Three pieces of follow-up would close most of the gaps: reading a real BCG and a real Bain deck for title and archetype practice, checking Minto and Zelazny against the books, and inspecting rendered slides and published report exhibits for the visual claims. Until then, the safest design is the one the firms' own tools point to: a human owns audience, answer and storyline; the skill drafts inside a constrained layout library; an automated critique grades the draft; and no number reaches a client that a person has not traced to its source.
