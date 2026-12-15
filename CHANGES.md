# Changes

## 2026-12-01 · Revision 3b (proofread and landing page)

- Proofread every rendered page; the build has no overfull or underfull boxes and no LaTeX or BibTeX warnings.
- Paragraph headings in section 2 now sit inline, which removes the large gaps above them.
- Reworded the figure caption and one sentence in section 7 so neither ends on a single word.
- References: titles now keep their capitalization. This fixes "Satya nadella", "I call" and "Time Horizon". The HAI author is shortened to "Stanford HAI", and the Sreeni title uses ×.
- README rewritten as a landing page:
  - title, a 3-sentence abstract and the PDF link
  - author link to github.com/sanyare
  - section outline
  - BibTeX citation block

## 2026-12-01 · Revision 3

**Thesis and structure**
- Sharpened the thesis to one claim: when producing work is nearly free, the cost of work is the cost of trusting it, and durable margins go to whoever makes that trust cheap.
- New opening built around METR's trial. Developers were 19% slower with AI but believed they were 20% faster, a 39-point misjudgment.
- The closing now returns to that trial instead of restating the thesis.
- Comprehension debt moved into a new section, "The evidence from code", which reads each study through the cost model.
- Niches reframed as six markets, with vertical agents now in the table.

**Citations, re-checked against the source pages**
- GitClear: the "8× duplication" and "24.1% → 9.5% moved lines" figures were not on the page. They are replaced with what the page says: copy-pasted lines went from 8.3% to 12.3%, and moved lines from about 25% to under 10% (2021–2024).
- 11x: the 70–80% churn figure is attributed to one former employee, next to 11x's own 79% retention figure.
- METR: the 131-day doubling is labelled "since 2023", and the citation now points to the Time Horizon 1.1 post (29 Jan 2026).
- Rillet's total is corrected to $95M; the old text said "$100M+ each".
- Cursor is cited as a reported figure.
- x402's launch partners could not be re-checked because coinbase.com returned 403. They are left as logged in the original research.
- `research/sources.md` is updated to match.

**Skeptical-reader fixes**
- Added two objections: "Incumbents bundle it" and "The money is in generation", with Cursor as the counterexample.
- Merged the capex and time-horizon objections into one.
- Fixed "reliably" in the METR section; the 50% horizon means a model finishes the task half the time, not reliably.
- Removed uncited superlatives.
- Predictions reworded so they can be graded.

**Figures and tables**
- New Table 1 puts the three coding studies side by side.
- Market table gains "Who pays" and a row for vertical agents.
- The claims example is now a table (Table 3).

**Prose**
- Cut hedges, generic transitions and triplet lists.
- Removed phrases like "in miniature", "almost too neatly" and "Note what…".
- About 12% shorter overall: roughly 5,200 words, down from 6,000.

**Typesetting**
- Added caption styling, tighter lists, French spacing and PDF metadata.
- Removed the inputenc warning.
- Figure and table placement is now `[htbp]`.
- Builds with Tectonic with no warnings: 12 pages, about 10 of essay.
