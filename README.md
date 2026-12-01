# The Verification Economy

**Where value goes when generating work becomes free.** An essay by Sanya Reddy, 30 November 2026.

**[Read the PDF →](paper.pdf)**

AI is making the first draft of almost any work nearly free. Inference prices fall roughly an order of magnitude a year, and the length of task an agent can finish doubles every four to seven months. This essay argues that value therefore moves to whoever makes *verification* cheap: knowing the work is right, who made it, and who answers for it when it's wrong.

It follows that idea through the evidence on AI coding, then through five niches forming around AI:

- comprehension debt in AI-written code
- evals
- go-to-market tooling
- AI-native finance
- crypto × AI

It then turns the thesis into five rules for builders, and ends with what would prove it wrong and four predictions for the end of 2027.

## Files

| File | What it is |
|---|---|
| [`paper.pdf`](paper.pdf) | The essay (13 pages: about 10 of essay plus references) |
| [`paper.tex`](paper.tex), [`refs.bib`](refs.bib) | LaTeX source and BibTeX references |
| [`research/sources.md`](research/sources.md) | Every source used, with URL, date, what it says and a reliability note |

## Build

```bash
tectonic paper.tex
```

[Tectonic](https://tectonic-typesetting.github.io) downloads the LaTeX packages it needs and runs BibTeX automatically.

## Related work

- [Viva](https://github.com/sanyare/viva): an AI oral exam that grades whether you understand AI-written code. Its research log is the first-hand data behind section 3.
