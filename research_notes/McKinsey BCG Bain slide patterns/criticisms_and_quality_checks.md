# Criticisms, failure modes and quality checks for McKinsey/BCG/Bain-style decks

Reading notes on evidence quality (applies throughout):
- "Fetched" = I opened the page and extracted the content. "Snippet" = seen only in a search-result summary; wording and attribution should be re-checked before quoting.
- Most slide-craft sources are training/template vendors run by ex-consultants (Slideworks, Deckary, My Consulting Offer, Umbrex). They are practitioner opinion with a commercial interest, not official firm standards. No official MBB style guide was retrieved.
- Press facts about AI tools come from Bloomberg (via Fortune) and Business Insider (via AOL), both fetched.

## 1. What are the well-known criticisms of consulting slide decks, and who makes them?

### Takeaway
The strongest documented criticisms are not of consulting decks specifically but of slide-based reasoning generally (Tufte, the Columbia Accident Investigation Board, Bezos): bullets fragment argument, bury caveats in low-level sub-points, and let authors skip the hard work of connecting ideas. Consulting-specific criticism (jargon, forced 2x2s, padding, "theatre") is mostly blog and opinion-level, and since 2025 has been joined by a new one: AI-generated "workslop"/"trendslop" that looks like consulting output without the substance.

### Cited Findings
- (Fetched) Tufte's criticisms, as quoted in a Government Executive article reproduced on his own site: PowerPoint's cognitive style "Suffocates evidence and thought with bullet points"; "Makes it difficult to print much data on a slide"; "offers little opportunity for intellectual digression, since slides are presented in sequence"; encourages "generic, mushy, simplistic thought"; turns serious discussion "into a sales pitch." — [edwardtufte.com, The Columbia Evidence](https://www.edwardtufte.com/notebook/the-columbia-evidence/)
- (Fetched) Tufte called the Boeing slide on Columbia foam-strike risk "classically bad PowerPoint" and a "festival of bureaucratic hyper-rationalism"; the article describes key findings buried in sub-headings under a muddle of headings and bullets. — [edwardtufte.com](https://www.edwardtufte.com/notebook/the-columbia-evidence/)
- (Fetched, partial quotes) The Columbia Accident Investigation Board wrote "It is easy to understand how a senior manager might read this PowerPoint slide" [and not realise it addressed a life-threatening situation], and "The board views the endemic use of PowerPoint briefing slides instead of technical papers" as "an illustration of the problematic methods of communication at NASA." — [edwardtufte.com](https://www.edwardtufte.com/notebook/the-columbia-evidence/)
- (Snippet) Tufte self-published "The Cognitive Style of PowerPoint" in 2003 (27 pages); he argues PowerPoint encourages deep bullet hierarchies that lead presenters to hide information inadvertently or wilfully. — [Farkas, "Toward a Better Understanding of PowerPoint"](https://faculty.washington.edu/farkas/dfpubs/Farkas-Toward%20A%20Better%20Understanding%20of%20PowerPoint.pdf)
- (Snippet) Tufte is contested: several experts disagreed strongly; the counter-argument (Kosslyn and others) is that the author's skill, not the tool, determines quality, and one commentator says "the problem is with the talk, not with the tool." — [Five Experts Dispute Edward Tufte](https://www.robertgaskins.com/files/five-experts-dispute-edward-tufte-on-powerpoint-sociable-media-cliff-atkinson.htm); [Don Norman, In Defense of PowerPoint](https://jnd.org/in-defense-of-powerpoint/)
- (Fetched) Bezos, 2004 internal email: "The reason writing a 'good' four page memo is harder than 'writing' a 20-page PowerPoint" is that "the narrative structure of a good memo forces better thought" (and better understanding of what is more important than what, and how things relate). — [CNBC, 23 Apr 2018](https://www.cnbc.com/2018/04/23/what-jeff-bezos-learned-from-requiring-6-page-memos-at-amazon.html)
- (Fetched) Bezos, 2018 shareholder letter: Amazon executives "don't do PowerPoint"; six-page narrative memos are read silently at the start of meetings ("study hall") because otherwise "the executives, like high school kids, will try to bluff their way through a meeting"; "The great memos are written and rewritten, shared with colleagues who are asked to improve the work"; "a great memo probably should take a week or more." — [CNBC](https://www.cnbc.com/2018/04/23/what-jeff-bezos-learned-from-requiring-6-page-memos-at-amazon.html)
- (Snippet) Sources differ on the Amazon format: "six-page" versus "4-6 page" narrative; reading time about 30 minutes in one account. — [Inc.](https://www.inc.com/carmine-gallo/jeff-bezos-bans-powerpoint-in-meetings-his-replacement-is-brilliant.html)
- (Snippet) Martin Fowler argues hybrids that try to be both slides and document ("slideuments") are neither good presentations nor good documents. — [martinfowler.com, Never Send The Slides](https://martinfowler.com/articles/never-send-slides/)
- (Fetched) Storytelling with Data: "circulated slides and presentation decks are related, but they are not the same thing"; dense tables and bullets force people to "split their attention between reading the screen and listening to the presenter." — [Storytelling with Data](https://www.storytellingwithdata.com/blog/pre-reads-and-presentations-are-not-the-same)
- (Snippet, opinion blog) Consulting-specific critique: decks exist "to produce the impression of expertise, not the substance of it"; the 2x2 has axes "always labeled with jargon" and quadrants named so the desired one looks obvious; an unsourced claim that a 94-slide deck holds about four slides of substance. — [reidsterling blog, "fog machine"](https://reidsterling.pages.dev/blog/fog-machine-explained)
- (Snippet) "Corporate critics frequently dismiss the management consulting profession as an overpriced exercise in graphic design"; the defence is that most project effort occurs before slides are drafted. — [Think Insights, Consultants Just Make Slides](https://thinkinsights.net/insights/consultants-just-make-slides)
- (Snippet) Practitioners explain density as a response to constraints: an RFP gives "45 min to present 4 hours of content, so you have to cram it all in the deck as a leave behind." — [Blind thread, "Slides with paragraphs"](https://www.teamblind.com/post/slides-with-paragraphs-xzbfu1tb)
- (Fetched) Jargon is flagged inside the profession too: a consultant's proofreading guide tells reviewers to remove superfluous, flowery or vague "consulting-y" language. — [Consultant's Mind](https://www.consultantsmind.com/2015/08/22/consultants-are-serious-proof-readers/)
- (Snippet) Frameworks as decoration: the BCG growth-share matrix "was never meant to be a classification exercise. It was a tool for making specific decisions about where to invest and where to divest"; BCG itself said in 2014 the horizontal axis needs replacing because market share no longer strongly predicts performance. — [StrategyU](https://strategyu.co/bcg-growth-share-matrix); [BCG, Classics Revisited 2014](https://www.bcg.com/publications/2014/growth-share-matrix-bcg-classics-revisited.aspx)
- (Snippet) New 2025-26 criticism: HBR/BetterUp define "workslop" as "AI generated work content that masquerades as good work, but lacks the substance to meaningfully advance a given task"; Fortune (10 Apr 2026) reports researchers coined "trendslop" for LLMs gravitating to the same consulting jargon when asked to resolve workplace problems. — [Fortune, workslop](https://fortune.com/2025/09/23/ai-workslop-workshop-workplace-communication/); [Fortune, trendslop](https://fortune.com/2026/04/10/what-is-trendslop-llm-hidden-bias-bad-advice-workplace-consultants/)

### Inferences
- The Tufte/CAIB failure mode maps directly onto a deck check: is the single most decision-relevant caveat or risk in the title or first-level text, or buried in a sub-bullet or footnote?
- The Bezos critique maps onto a check of connective logic: bullets allow items to sit side by side without stating how they relate ("because", "therefore", "despite"). A deck that survives being rewritten as a one-page prose narrative has real logic; one that does not is a list.
- "Forced framework" has a testable form: does the framework produce a decision (as the growth-share matrix was designed to) or merely sort items into boxes?
- An AI skill is especially exposed to the "trendslop" criticism: fluent consulting vocabulary is the model's default register, so jargon should be treated as a defect to be actively removed, not a style marker to be added.

### Gaps
- "False precision" and "conclusions unsupported by the evidence shown" were not found as named criticisms in a citable press or academic source; they appear only implicitly (e.g. "hallucinated numbers", unsourced figures). No FT/Economist/HBR article specifically critiquing MBB deck style was retrieved.
- Tufte's original essay text and the Wired "PowerPoint Is Evil" piece were not opened; quotes above come via his site's reproduction of a Government Executive article.
- Book-length critics of consulting (e.g. "The Big Con") were not checked for deck-specific criticism.

## 2. What are the most common slide-level mistakes cited by ex-consultants and trainers?

### Takeaway
Sources converge on a short list: topic titles instead of takeaway titles, more than one message per slide, body content that does not prove the title, missing sources/labels, inconsistent formatting, decoration, and shrinking fonts to fit. Several give usable numeric rules (title at most 15 words and 2 lines; 2 font families; 3-4 colours).

### Cited Findings
Titles
- (Fetched) Slideworks (founders ex-McKinsey and ex-BCG): an action title states the main takeaway in one sentence; conventional titles "simply summarize the content of a slide." Length: "Ideally, they should fit within one or max two lines, up to 15 words"; "NEVER have a title that is longer than two lines." If it will not fit, the slide has more than one message and should be split; shrinking the font is the wrong fix. — [Slideworks, action titles](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey)
- (Fetched) Slideworks' named title mistakes with before/after: Generic ("Supply chain processes can be optimized" -> "Optimize supply chain processes to reduce costs by 20%"); Wordy; Summary of process rather than result ("We interviewed experts..." -> "8 potential high-impact cost reduction levers identified"); Obvious ("Focus on sales will help increase revenues"); Passive voice; Complex; Topic-only ("Historical development in revenue and costs"). — [Slideworks](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey)
- (Fetched) Deckary (author "Bob", former McKinsey and Deloitte): contrast "Market Overview" with "German market growing 12% annually, 3x faster than US"; "If you find yourself writing 'and' in your action title, you probably need two slides." — [Deckary, slide standards](https://deckary.com/blog/consulting-slide-standards)
- (Snippet) "If the title could apply to almost any page, it is probably too generic"; the exhibit must directly support the title; hedge preliminary findings. — [Umbrex, Building Strong Consulting Slides](https://umbrex.com/resources/the-consulting-career-guide/building-strong-consulting-slides/)

One message, title-body fit
- (Fetched) "If you can't state your message in one sentence, you have multiple messages." Everything on the slide should answer "Why should I believe the action title?"; cut data that does not support it. Structure: title, 2-4 supporting arguments, evidence. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) My Consulting Offer's 12 mistakes: (1) jumping in without a plan, (2) skipping the hypothesis, (3) not aligning with your manager, (4) leading with the analysis not the answer, (5) not structuring the document logically, (6) no table of contents/section dividers, (7) cramming too much on each slide, (8) weak action titles, (9) irrelevant charts ("ask what it proves" before building), (10) inconsistent formatting, (11) missing details, (12) unprofessional visuals. — [My Consulting Offer](https://www.myconsultingoffer.org/case-study-interview-prep/consulting-slide-deck/)
- (Snippet) Title-body repetition is a distinct fault: header states the message and the body merely restates it rather than proving it. — [think-cell, Text Content](https://think-cell.com/en/order/academics/becoming-visual/2/text) (attribution uncertain; from search summary)
- (Snippet) Density is not the same as text volume: "The objective is not minimal text. It is rapid understanding." — [Umbrex](https://umbrex.com/resources/the-consulting-career-guide/building-strong-consulting-slides/)

Charts, sources, labels
- (Fetched) "Missing details": chart titles, axis labels, legends, sources, footnotes, page numbers or logos omitted; fix is to include them on every slide. — [My Consulting Offer](https://www.myconsultingoffer.org/case-study-interview-prep/consulting-slide-deck/)
- (Fetched) Source line "required for any quantitative claim"; page number always. Decorative elements to delete: clip art, stock photos, fancy transitions, 3D charts. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Snippet) Vague quantifiers are a mistake: replace "significant growth" with a specific percentage. — [Deckary, consulting-quality slides](https://deckary.com/blog/consulting-quality-slides)
- (Snippet) Non-MECE lists: the usual error is overlapping categories (example of profitability levers where the first and third overlap). — [Deckary, MECE](https://deckary.com/blog/mece-framework-consulting)
- (Snippet, one reader's notes on Zelazny) Chart rules attributed to "Say It With Charts": fewer than 6 pie segments, most important segment at 12 o'clock, bar gaps narrower than bars, show numbers within bars. — [Goodreads](https://www.goodreads.com/book/show/243114)
- (Snippet) Rasiel, "The McKinsey Way" (via third-party summary): "One chart, one message", stated in the chart's title. — [Antoine Buteau summary](https://www.antoinebuteau.com/lessons-from-ethan-m-rasiel.md)

Formatting
- (Fetched) Numeric rules from Deckary: max 2 font families; identical title size and position on every slide (titles "should not shift position when flipping through the deck"); 3-4 colour palette; accent colour to highlight key data, grey for secondary; colour meaning consistent across slides; leave white space; "If content doesn't fit, the problem is the content, not the formatting." — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Parallel structure: bullets in a list should all begin the same way (all verbs or all nouns); tables need consistent cell alignment and no hidden wrapped text. — [Consultant's Mind](https://www.consultantsmind.com/2015/08/22/consultants-are-serious-proof-readers/)

Deck-level
- (Fetched) AI-typical deck faults that are also human faults: "sudden jumps in logic" between slides; "three slides that essentially say the same thing in slightly different words"; filler phrasing ("in today's fast-paced world"). — [Slideworks, AI vs consulting decks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)
- (Fetched) Time allocation: 40% story structure, 30% analysis, 30% design; "most people invert this." — [Deckary](https://deckary.com/blog/consulting-slide-standards)

### Inferences
- A mechanical lint list can be derived directly: title is a full sentence with a verb; <= 15 words; <= 2 lines; no " and " joining two claims; contains a number where the body is quantitative; is not a generic statement that could head any slide; is not a process description.
- Title-body fit can be checked by asking, for each body element, "does this help prove the title?" and, for the title, "is the number/claim in the title actually visible in the exhibit?"
- Orphan slides and redundant slides are detected at storyline level (title read-through), not at slide level.
- "Inconsistent numbers across slides" and "unlabelled axes/units" are cited far less explicitly than title errors in these sources; they are covered generically under "missing details" and "source every number." They should still be in a checklist, but the evidence base here is thinner.

### Gaps
- Analyst Academy and Management Consulted pages could not be retrieved (search did not surface Analyst Academy; Management Consulted returned HTTP 403). Slide Science was not checked.
- No source gave an explicit rule on cross-slide numeric consistency (same figure, same rounding, same base year), unit labelling, or footnote numbering conventions.
- Zelazny's and Minto's primary texts were not accessed; attributions above are second-hand.

## 3. What review practices do the firms use?

### Takeaway
The well-evidenced practices are author-run tests: the title read-through, the so-what test applied to every element, the one-sentence/elevator test, a pre-send checklist, and multi-pass proofreading (structure first, then typos). Named firm rituals in the brief (partner "red pen" markups, "overnight test", "airplane test") were not confirmed in any source I retrieved.

### Cited Findings
- (Fetched) Title read-through ("titles test" / "flipping through the deck"): "Can someone understand the argument from the titles alone? If not, the action titles need work." — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Slideworks' four title tests: title-only (reader grasps the message from the title alone), storyline ("read only the slide titles"), stand-alone (title makes sense without the slide), and action ("could a reader act on the title alone?"). Forcing function: if a good title is hard to write, the slide is probably unclear or unnecessary. — [Slideworks](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey)
- (Snippet) Why the title test matters: "a managing partner might flip through your 80-page deck in ten minutes, reading only the titles." — [Deckary, consulting-quality slides](https://deckary.com/blog/consulting-quality-slides)
- (Snippet) So-what test at element level: point at any element and ask "so what?"; "If you can't connect it directly to your action title, it shouldn't be there." — [Deckary, consulting presentations guide](https://deckary.com/blog/pillar-consulting-presentations-guide)
- (Snippet, third-party summary of Rasiel) Elevator test: explain the solution and its logic clearly enough to convey during a short elevator ride; "If you can't, you haven't understood it well enough." — [Antoine Buteau summary of The McKinsey Way](https://www.antoinebuteau.com/lessons-from-ethan-m-rasiel.md)
- (Fetched) 60-second rule: each slide explainable in 60 seconds or less. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Ghost deck before PowerPoint: one-sentence recommendation -> 3-5 supporting arguments (section headers) -> action titles per slide -> review titles alone -> only then build. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Manager alignment as a QC step: share hypothesis and plan early; do not present a "final" version without interim feedback. — [My Consulting Offer](https://www.myconsultingoffer.org/case-study-interview-prep/consulting-slide-deck/)
- (Fetched) Deckary's pre-presentation checklist. Structure: every slide has an action title (complete sentence, max 2 lines); exactly one message; titles alone tell the story; recommendation first. Formatting: max 2 font families; title position fixed; limited consistent colours; white space. Credibility: every data point sourced; page numbers; no decoration; text readable at presentation distance. Story: executive summary captures the full argument; sections build logically; appendix holds backup for anticipated questions. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Multi-pass proofreading: 2-3 passes, "Each of these 'levels' of proof-reading should ideally be done separately" — strategic (section order, each paragraph makes a point, direct style) then tactical (spelling that spellcheck misses, its/it's, parallel structure) then visual (clean graphs, consistent font/size/bullets/alignment, page numbers, page breaks, print settings, table alignment). Final proofread by the author, reading aloud. Give proofreaders specific instructions. — [Consultant's Mind](https://www.consultantsmind.com/2015/08/22/consultants-are-serious-proof-readers/)
- (Fetched) Why typos matter (anecdotes): a partner found two typos in a printed proposal after two proofreaders missed them; a boutique-firm CEO found seven typos in a 100+ slide deck and said they suggested the author did not care about the work or the client. — [Consultant's Mind](https://www.consultantsmind.com/2015/08/22/consultants-are-serious-proof-readers/)
- (Snippet) Authors "read what they planned to write rather than what's actually on the page"; log each problem with its slide number and fix one category at a time. — [Wharton Communication Program, Self-Editing](https://communicationprogram.wharton.upenn.edu/library/self-editing/)
- (Snippet) Production support exists as a distinct function: McKinsey recruits "Business Presentation Specialist" trainees who "partner with our consultants to understand their needs". — [McKinsey careers posting](https://www.mckinsey.com/careers/search-jobs/jobs/businesspresentationspecialisttrainee-84790)
- (Snippet, vendor self-description, unverified) A slide-production vendor says its designers come from McKinsey's graphics team in India and work US overnight hours (10:30pm-7:30am EST). — [Flevy PowerPoint services](https://flevy.com/powerpoint-services)
- (Snippet, unverified blog claim) "A McKinsey partner cuts ten slides for every one that survives." — [Supernormal](https://www.supernormal.com/blog/mckinsey-presentation-playbook)
- (Fetched) BCG has automated part of the review: Deckster's "review this" feature grades junior consultants' slides against best practices. — [Business Insider via AOL, Apr/May 2025](https://www.aol.com/news/inside-ai-boom-thats-transforming-094401885.html)
- (Fetched) McKinsey's "Tone of Voice" agent checks documents against the firm's writing style. — [Business Insider via AOL](https://www.aol.com/news/inside-ai-boom-thats-transforming-094401885.html); [Fortune/Bloomberg, 2 Jun 2025](https://fortune.com/2025/06/02/mckinsey-ai-consulting-powerpoints-proposal-technology/)
- (Fetched) Ex-McKinsey recommendation for AI in review: use AI "as a second reader to flag off-message titles and repetitive slides", and for the hygiene sweep of "spelling, alignment, consistency, and missing footnotes"; humans make the final cuts. — [Slideworks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)

### Inferences
- A critique pass for an AI skill should mirror the documented order: storyline (title read-through, orphan/redundant slides) -> slide logic (so-what, title-body fit) -> evidence (sources, numbers) -> hygiene (formatting, typos). Mixing levels in one pass is what the proofreading source warns against.
- The firms themselves now treat "grade this slide against best practice" and "check tone" as automatable (Deckster, Tone of Voice), which supports building a self-critique step into a generation skill.
- A numeric tie-out (every figure that appears twice matches; exec-summary numbers equal the body numbers; totals sum) is a logical extension of "check consistency", but it is my inference, not a documented firm practice in these sources.

### Gaps
- No source confirmed "red pen" partner markups, the "overnight test", or the "airplane test" by those names. Treat them as unverified folklore unless another researcher has sources.
- No first-hand description of MBB visual-graphics team workflow (turnaround, what they check) from a firm source beyond the job posting.
- No documented convention for footnote ordering, rounding, or number tie-outs. Zelazny's "Say It With Presentations" checklist and Minto's review questions were not accessed.

## 4. How do conventions differ between a live-presented deck and a read-ahead/leave-behind?

### Takeaway
Communication specialists say presented slides should be sparse and paced one idea at a time, while documents read alone should carry full sentences, context and an appendix, and that one artefact rarely does both well. Consulting decks are deliberately built as stand-alone reading documents, which is why action titles carry so much weight and why they draw "slideument" criticism when projected.

### Cited Findings
- (Fetched) Live: "break the content into a sequence where each slide supports a specific point"; "revealing one idea at a time instead of showing everything at once"; "Keep slides sparse so the audience focuses on you and your spoken narrative"; focus on implications and decisions rather than restating every figure. — [Storytelling with Data](https://www.storytellingwithdata.com/blog/pre-reads-and-presentations-are-not-the-same)
- (Fetched) Pre-read: "organize the content into a clear summary designed for solo reading"; "Bold takeaway headers immediately signal where to look first"; complete sentences beneath; sparing colour tied to the data; detailed tables "move to an appendix as a reference." — [Storytelling with Data](https://www.storytellingwithdata.com/blog/pre-reads-and-presentations-are-not-the-same)
- (Fetched) Duarte's "Slidedocs" are "visual documents that deliver information to help teams digest ideas at their own pace", "skimmable", for "insightful pre-reads or inspiring leave-behinds"; presentations are for persuasion and "not always the right vehicle to deliver information." — [Duarte, Slidedocs](https://www.duarte.com/resources/books/slidedocs/)
- (Snippet) Duarte: decide first whether the deck will be projected or left behind; if both, keep projected slides visual and put supporting detail in speaker notes. — [Duarte](https://www.duarte.com/?p=41191)
- (Snippet) Consulting slides "serve as standalone documents that can be read without a presenter." — [Deckary](https://deckary.com/blog/consulting-quality-slides)
- (Snippet) A leave-behind may need additional context, methodology, assumptions or footnotes compared with the presented version. — [Umbrex](https://umbrex.com/resources/the-consulting-career-guide/building-strong-consulting-slides/)
- (Snippet) Practitioners on Wall Street Oasis describe making two versions: one to present, one to leave behind. — [Wall Street Oasis](https://www.wallstreetoasis.com/forums/delicate-art-of-deck-making)
- (Fetched) Live-readability checks: each slide explainable in 60 seconds; "If you must read every word aloud, there is too much text"; all text readable at presentation distance. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Snippet) A single-focus slide should be scannable in about 5 seconds. — [Supernormal](https://www.supernormal.com/blog/mckinsey-presentation-playbook)
- (Fetched) Amazon's alternative for the read-ahead case: a prose narrative read silently in the meeting, so discussion starts from shared context. — [CNBC](https://www.cnbc.com/2018/04/23/what-jeff-bezos-learned-from-requiring-6-page-memos-at-amazon.html)

### Inferences
- A generation skill should ask (or infer) the mode up front and switch density rules: live = one idea, large type, minimal text, detail in notes/appendix; read-ahead = full-sentence titles, self-explanatory exhibits, explicit sources/assumptions, executive summary that stands alone.
- The checks differ by mode. Read-ahead: "can a reader who was not in the room follow this with no narration?" Live: "can this slide be absorbed in seconds and talked to for a minute?"
- For both modes the title read-through still applies; it is the one convention common to all sources.

### Gaps
- No MBB-internal guidance distinguishing "presentation" from "document" versions was found; the distinction comes from communication specialists and forum posts.
- No authoritative density numbers (word counts, minimum font sizes) for either mode were found.

## 5. What recent shifts are documented (2020-2026), including generative AI for slides?

### Takeaway
Well documented: all three firms run internal generative-AI platforms (McKinsey Lilli, BCG Deckster/GENE/ChatGPT Enterprise, Bain Sage), with McKinsey and BCG explicitly using them for slide creation and review by 2025. Reported limits are that output is generic, over-full and needs heavy editing and fact-checking. Not documented in what I found: any dated shift to lighter, shorter or web-based deliverables.

### Cited Findings
Documented facts (press / firm statements)
- (Fetched) McKinsey Lilli launched 2023, named after Lillian Dombrowski; draws on the firm's proprietary knowledge; through its agents employees can create PowerPoint slides from simple prompts; a "Tone of Voice" tool adjusts tone; over 75% of employees use it monthly; confidential client data may only be entered into Lilli, not ChatGPT. Kate Smaje (global leader of technology and AI): "Do we need armies of business analysts creating PowerPoints? No, the technology could do that"; "It's not necessarily that I'm going to have fewer of them, but they're going to be doing the things that are more valuable to our clients." Headcount about 40,000, down from more than 45,000 at end-2023 (not attributed to AI). — [Fortune/Bloomberg, 2 Jun 2025](https://fortune.com/2025/06/02/mckinsey-ai-consulting-powerpoints-proposal-technology/)
- (Fetched) Lilli covers over 100,000 documents and interviews; over 70% of 45,000 employees use it, about 17 times a week (senior partner Delphine Zurkiya); a McKinsey case study reports 30% time saved on gathering/synthesising. Early limitations: "prompt anxiety", and the tool was not originally designed to parse PowerPoints, where much of the firm's knowledge sits. Anonymous Fishbowl commenters called the tools "functional enough" and best for "very low stakes issues." — [Business Insider via AOL, Apr/May 2025](https://www.aol.com/news/inside-ai-boom-thats-transforming-094401885.html)
- (Fetched) BCG Deckster: slide editor trained on 800 to 900 templates; "review this" feature grades junior consultants' slides against best practices; about 40% of associates use it weekly (partner Scott Wilder). BCG has eight or nine internal gen-AI tools; staff have built over 18,000 custom GPTs on ChatGPT Enterprise (rolled out 2023); GENE is a conversational agent with a deliberately robotic voice. A Fishbowl post asked "how worried should we be about our jobs?" — [Business Insider via AOL](https://www.aol.com/news/inside-ai-boom-thats-transforming-094401885.html)
- (Fetched/Snippet) Bain: Sage is a proprietary chat platform powered by OpenAI (Bloomberg); Bain's 2023 press release lists it among 12 gen-AI tools deployed; Bain's careers blog (2025, self-reported) says Sage is integrated with Microsoft Copilot and teams have created 19,000+ custom GPTs. No Bain slide-specific tool was named in any source. — [Fortune/Bloomberg](https://fortune.com/2025/06/02/mckinsey-ai-consulting-powerpoints-proposal-technology/); [Bain press release 2023](https://www.bain.com/about/media-center/press-releases/2023/bain--company-makes-pioneering-deployments-of-state-of-the-art-ai-tools-worldwide/); [Bain careers blog](https://www.bain.com/careers/life-at-bain/careers-blog/five-ways-bain-is-leading-with-ai/)
- (Snippet) McKinsey's current visual identity dates from February 2019 (with Wolff Olins): logo, custom typefaces, palette, icon set. — [Slideworks, decoding McKinsey's visual identity](https://slideworks.io/resources/decoding-mckinseys-visual-identity-and-powerpoint-template)
- (Snippet) Sternfels is reported second-hand as saying McKinsey's agents saved 1.5 million hours in a year; treat as unverified. — [Entrepreneur](https://www.entrepreneur.com/business-news/mckinsey-consultants-are-letting-ai-take-over-their-work)

Opinion / practitioner assessment of AI-made slides
- (Fetched; ex-McKinsey author, template vendor, updated 1 Jul 2026) Seven ways AI decks differ from consulting decks: "AI optimizes for the average, so it produces the generic"; "AI skips the strategic thinking and jumps straight to slides"; "AI doesn't iterate on storylines"; "AI overfills slides"; "AI hallucinates numbers and conclusions"; "AI writes fluff, not insight"; "AI doesn't pay attention to the small layout details that make a difference." Also: output is "notoriously wordy"; authors anchor on the first AI-stated figure and then hunt for supporting data; slides reach an "80%" finish and feel "off" on spacing, emphasis and font balance. — [Slideworks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)
- (Fetched) Recommended split: human keeps audience/outcome and storyline decisions; AI drafts slide stubs and first-pass titles, suggests layouts, acts as second reader, runs hygiene checks; the human finds and verifies data. "Treat AI as a first-year consultant you direct." — [Slideworks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)
- (Snippet) A May 2026 review by a former McKinsey consultant: "No AI tool yet generates slides ready to send to a client without significant editing"; fully invented body content took longer to fix than writing from scratch. — [FindSkill](https://findskill.ai/blog/consultants-claude-slides-client-deck-workflow/)
- (Snippet, vendor) AI shifts consulting cost from producing to checking; every claim in an AI draft still has to be verified before it reaches a client. — [FifthRow](https://www.fifthrow.com/blog/ai-workslop-review-tax-consulting)
- (Snippet) Cautionary case outside MBB: Deloitte Australia's government report contained AI-generated errors; sources disagree on the fee (about $440,000 vs $289,000). — [eWeek](https://www.eweek.com/news/ai-tools-cause-workslop/)
- (Snippet) Sources conflict on whether McKinsey decks are getting lighter: one guide calls the new template clean and minimalist with icons reducing text; others say body slides remain "more information-dense than what many slide design experts would recommend" and "highly structured and often text-heavy." None dates a change. — [Slideworks](https://slideworks.io/resources/decoding-mckinseys-visual-identity-and-powerpoint-template); [SlideModel](https://slidemodel.com/mckinsey-presentation-structure/)

### Inferences
- The reported AI failure modes are precisely the classic human ones (generic titles, over-full slides, unsupported numbers, redundant slides), so a critique checklist built from sections 2-3 doubles as an AI-output checklist; add explicit "every number traces to a provided source" and "no filler phrases" items.
- The firms' own tools are template-bound (Deckster trained on 800-900 templates) and include a grading step, suggesting the proven pattern is constrained layouts plus automated review, not free-form generation.
- Usage figures differ between sources (over 70% of 45,000 in the BI piece vs over 75% monthly and about 40,000 staff in Bloomberg a month later); they describe different dates and measures and should not be merged.

### Gaps
- No reliable source documented a 2020-2026 move to shorter decks, lighter decks, or interactive/web-based deliverables at MBB. This may be true but is unsupported here.
- McKinsey's own Lilli page returned HTTP 503, so firm-stated limitations and any template-conversion agent details were not verified.
- No press report gave accuracy or error rates for Lilli or Deckster slide output, and no Bain slide-generation tool was identified.
- Nothing after mid-2026 on these tools was found; newer releases may exist.

## 6. What makes a consulting deck feel creative or memorable rather than formulaic?

### Takeaway
Evidence here is thin and mostly inferential. What sources do support: memorability comes from a specific, non-obvious, decision-forcing message (not from decoration), and the frameworks that became iconic did so because they compressed a decision onto one page.

### Cited Findings
- (Fetched) Titles should be "Insightful": avoid claims that are obviously true (bad example: "Focus on sales will help increase revenues"); include the key quantitative takeaway. — [Slideworks](https://slideworks.io/resources/how-to-write-action-titles-like-mckinsey)
- (Fetched) Formulaic output is the named weakness of AI decks: "AI optimizes for the average, so it produces the generic"; "AI writes fluff, not insight"; human value lies in audience/outcome definition and iterating the storyline with stakeholders. — [Slideworks](https://slideworks.io/resources/how-consulting-decks-differ-from-ai-generated-decks-and-how-to-use-ai-well)
- (Snippet) The growth-share matrix put "an entire corporate portfolio on a single page" and at its peak was used by about half of Fortune 500 companies; it was built for a specific client decision (Mead Paper acquisition strategy), not as a classification exercise. — [BCG, Classics Revisited](https://www.bcg.com/publications/2014/growth-share-matrix-bcg-classics-revisited.aspx); [StrategyU](https://strategyu.co/bcg-growth-share-matrix)
- (Fetched) Decoration works against credibility in this genre: delete clip art, stock photos, 3D charts; use accent colour only to highlight the key data point. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) The ghost-deck method starts from a one-sentence recommendation; most of the effort (40%) should go to story structure. — [Deckary](https://deckary.com/blog/consulting-slide-standards)
- (Fetched) Bezos on what makes a narrative great: "The great memos are written and rewritten, shared with colleagues who are asked to improve the work"; "a great memo probably should take a week or more." — [CNBC](https://www.cnbc.com/2018/04/23/what-jeff-bezos-learned-from-requiring-6-page-memos-at-amazon.html)

### Inferences
- Creativity in this genre is located in the argument, not the styling: a governing thought that is specific and arguable, a framing the client has not already seen, and one exhibit that carries the decision (a "signature chart") in the way the growth-share matrix did.
- A practical test for "formulaic": could this title, framework or chart be dropped unchanged into a deck for a different client? If yes, it is generic. This follows from the Umbrex "could apply to almost any page" test and the Slideworks "obvious" title fault.
- Visual metaphors and custom diagrams should be rare and must encode the logic (e.g. a funnel only where there is real attrition); the sources' consistent hostility to decoration implies a metaphor that does not carry information counts as chart junk.
- Iteration is the mechanism: every source that discusses quality attributes it to rewriting the storyline, not to a first draft.

### Gaps
- No practitioner source was found that directly discusses "signature charts", "unexpected framing", "governing thought" as a creativity device, or sparing use of visual metaphor. Minto's "governing thought" concept was not sourced. The points above on those topics are inference, not cited fact.
- No interviews with MBB partners or design leads on what distinguishes memorable decks were found.
