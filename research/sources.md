# Sources: "The Verification Economy"

Collected 2026-11-30 by web search (standard/extended), a few page reads, and the Internet Archive availability API. Human scale: about 25 searches and 7 page reads, no logins, no scraping. "Accessed" is 2026-11-30 for every row unless noted. **Reliability** marks primary research (P), company/investor writing with an interest (I), and press or secondary summaries (S).

## Capability and cost curves

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 1 | Kwa et al. (METR), *Measuring AI Ability to Complete Long Tasks* | https://arxiv.org/abs/2503.14499 | 2025-03 | 50% "time horizon" of frontier agents grew exponentially 2019–2025, doubling about every 7 months; 170 tasks; faster on SWE-bench Verified. | P |
| 2 | METR blog, Time Horizon 1.1 | https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/ | updated 2026-01 | TH1.1 (metr.org/blog/2026-01-29-time-horizon-1-1/, 29 Jan 2026): post-2023 doubling time 131 days (~4.3 months), vs 165 under TH1; post-2024 89 days. Verified against METR's page 2026-12-01. | P/S |
| 3 | Wikipedia, METR | https://en.wikipedia.org/wiki/METR | 2026 | Summarizes the time-horizon work, the 2026 update and criticism of the metric. | S |
| 4 | Epoch AI, *LLM inference price trends* | https://epoch.ai/data-insights/llm-inference-price-trends | 2025-03 | Price to reach a fixed performance level falls 9x–900x per year depending on the milestone (e.g. ~40x/yr for GPT-4-level GPQA). | P |
| 5 | Epoch AI, *The plunging price of thought* | https://epoch.ai/publications/the-plunging-price-of-thought | 2025–26 | Aggregate decline ~47%/quarter (~13x/yr); ~32%/quarter (~4.7x/yr) two years after a model is state of the art. Fastest drops are recent and may not persist. | P |
| 6 | Gundlach et al., *The Price of Progress* | https://arxiv.org/abs/2511.23455 | 2025-11 | Separates hardware/competition effects; algorithmic inference efficiency ~3x/yr. | P |
| 7 | Stanford HAI, *AI Index 2025* | https://hai.stanford.edu/ai-index/2025-ai-index-report | 2025-04 | GPT-3.5-level (MMLU 64.8%) inference fell from $20 to $0.07 per million tokens, Nov 2022–Oct 2024 (>280x). Hardware cost −30%/yr, energy efficiency +40%/yr. | P |
| 8 | a16z (Appenzeller), *LLMflation* | https://a16z.com/llmflation-llm-inference-cost/ | 2024-11 | ~10x/yr price decline for equivalent performance. | I |
| 9 | Fortune, Nadella on DeepSeek and Jevons paradox | https://fortune.com/2025/01/27/microsoft-ceo-satya-nadella-deepseek-optimism-jevons-paradox/ | 2025-01-27 | Nadella: as AI gets cheaper, use will "skyrocket"; Nvidia fell ~13% premarket that day. | S |
| 10 | NPR Planet Money, DeepSeek and Jevons | https://npr.org/sections/planet-money/2025/02/04/g-s1-46018/ai-deepseek-economics-jevons-paradox | 2025-02-04 | Explains Jevons (The Coal Question, 1865) and its application to AI compute. | S |
| 11 | Sequoia (Cahn), *AI's $600B Question* | https://www.sequoiacap.com/article/ais-600b-question/ | 2024-06 | AI must earn ~$600B/yr to justify infrastructure spend (Nvidia run-rate ×2 for TCO). Follow-up to 2023's "$200B question". | I |
| 12 | Foundation Capital, *AI leads a service-as-software paradigm shift* | https://foundationcapital.com/ai-service-as-software/ | 2024 | $4.6T opportunity: ~$2.3T outsourced services + ~$2.3T salaries. Firm also notes AI services have usage-linked marginal cost. | I |

## Coding tools and comprehension debt

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 13 | Becker et al. (METR), early-2025 OSS developer RCT | https://arxiv.org/abs/2507.09089 ; https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ | 2025-07-10 | 16 experienced devs, 246 tasks in their own repos: AI allowed → 19% slower. Devs predicted 24% speedup and still believed 20% speedup afterward. Authors caution against generalizing. | P |
| 14 | Anthropic, *How AI assistance impacts the formation of coding skills* | https://www.anthropic.com/research/AI-assistance-coding-skills | 2026-01-29 | RCT, 52 mostly junior engineers learning Trio: AI group 50% vs 67% on comprehension quiz; speedup not significant; biggest gap on debugging; follow-up-question users did better. | P |
| 15 | GitClear, *AI Copilot Code Quality 2025* | https://www.gitclear.com/ai_assistant_code_quality_2025_research | 2025-02 | 211M changed lines: page headline "4x growth in code clones"; copy/pasted lines rose 8.3% → 12.3% (2021–2024); "moved" (refactored) lines fell from 25% (2021) to under 10% (2024). Re-checked 2026-12-01; the earlier ~8x / 24.1% / 9.5% figures were not on the page and were removed from the essay. Vendor research. | I |
| 16 | Osmani, *Comprehension debt* | https://addyosmani.com/blog/comprehension-debt/ | 2025–26 | Defines comprehension debt as the gap between code that exists and code anyone understands; spec-first mitigation. | S |
| 17 | O'Reilly Radar, *Comprehension Debt: the hidden cost of AI-generated code* | https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/ | 2025–26 | Velocity, DORA, coverage can look healthy while understanding erodes; "false confidence". | S |
| 18 | arXiv 2604.13277, *Comprehension Debt in GenAI-Assisted Software Engineering Projects* | https://arxiv.org/abs/2604.13277 | 2026-04 | Student projects: black-box acceptance of AI code, skipped verification. | P |
| 19 | Hacker News comment (item 50386694) | https://news.ycombinator.com/item?id=50386694 | 2026 | "Offshoring understanding is the trend that many companies will pay in the form of comprehension debt." (From Viva research log row 22.) | S |
| 20 | Viva research log (author's own) | https://github.com/sanyare/viva/tree/main/research | 2026-11-29 | 54 demand signals; 17 on not being able to explain AI-written code, 7 on hiring skepticism; rederive (1.9k stars) as closest competitor. | P (own) |
| 21 | Karpathy, "vibe coding" post on X | https://x.com/karpathy/status/1886192184808149383 | 2025-02-02 | Coined "vibe coding". Date confirmed by several secondary sources (ADS-L, Know Your Meme). | P |
| 22 | TechCrunch, *Cursor has reportedly surpassed $2B in annualized revenue* | https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue | 2026-03-02 | Run-rate doubled in about three months (Bloomberg same day). Later reports of $4B and a SpaceX acquisition were not used: sourcing too thin. | S |

## Evals, agents, services

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 23 | Husain, *Your AI Product Needs Evals* | https://hamel.dev/blog/posts/evals/ | 2024-03-29 | Domain-specific evals (unit tests → human/LLM judges → A/B) are what separate products that improve from ones that stall. | S/I |
| 24 | Y Combinator Lightcone, *Vertical AI Agents Could Be 10X Bigger Than SaaS* | https://www.youtube.com/@ycombinator (episode, Nov 2024); summary https://techstartups.com/2024/12/03/why-vertical-ai-agents-could-be-10x-bigger-than-saas-insights-from-y-combinator/ | 2024-11 | Agents compete for labor budgets, not software budgets; could be 10x SaaS and produce hundreds of $1B companies. | I |

## GTM

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 25 | TechCrunch, *a16z- and Benchmark-backed 11x has been claiming customers it doesn't have* | https://techcrunch.com/2025/03/24/a16z-and-benchmark-backed-11x-has-been-claiming-customers-it-doesnt-have | 2025-03-24 | One former employee: "losing 70-80% of customers"; others said churn was high; 11x said retention was 79%. Re-checked 2026-12-01. | S |
| 26 | Yahoo Finance / Business Wire, Clay Series C | https://finance.yahoo.com/news/ai-gtm-platform-clay-hits-110752333.html | 2025-08-05 | $100M at $3.1B valuation, "GTM engineering" positioning. | S |
| 27 | The Next Web, Clay Series D | https://thenextweb.com/news/clay-raises-115m-series-d-7-1bn-valuation-wellington | 2026 | $115M at $7.1B; revenue undisclosed. | S |
| 28 | Sacra, *Clay crosses $150M/year* | https://sacra.com/research/clay-crosses-150m-year/ | 2026-05 | Estimated ~$150M ARR (estimate, not company-reported). | S |

## AI-native finance

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 29 | TechCrunch, Rillet $25M Series A (Sequoia) | https://techcrunch.com/2025/05/28/rillet-raises-25m-from-sequoia-to-automate-general-ledger-systems-using-ai | 2025-05-28 | AI-native general ledger / ERP for mid-market. | S |
| 30 | Built In, Rillet $70M Series B | https://builtin.com/articles/rillet-raises-70m-series-b-20250806 | 2025-08-06 | Co-led by a16z and ICONIQ. | S |
| 31 | Built In, Campfire $65M Series B | https://builtin.com/articles/campfire-raises-65m-series-b-20251017 | 2025-10-17 | AI-driven ERP; YC S23; Accel and Ribbit; >$100M raised total. | S |
| 32 | Author's FP&A model | https://github.com/sanyare (local: ~/Projects/fpa-model) | 2026-11 | Driver-based model, Monte Carlo, budget vs actual, auto-written board memo. | own |

## Crypto × AI

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 33 | Coinbase, *Introducing x402* | https://www.coinbase.com/developer-platform/discover/launches/x402 | 2025-05 | Open standard using HTTP 402 for stablecoin pay-per-request by agents; launch partners incl. AWS, Circle, Anthropic, NEAR. | I |
| 34 | a16z, *Big Ideas 2026 (part 3)* | https://a16z.com/newsletter/big-ideas-2026-part-3/ | 2025-12-11 | "Know Your Agent": the bottleneck moves from intelligence to identity; signed credentials linking agent → principal, permissions, reputation. | I |
| 35 | a16z crypto (Catalini, Hall), *The missing infrastructure for AI agents: 5 ways blockchains can help* | https://www.a16zcrypto.com/posts/article/5-ways-blockchains-help-ai-agents | 2026-04 | Identity, payments, governance, verification costs, user oversight. | I |
| 36 | Sreeni, *GENESIS Pt. I: What the F*ck Happened to Crypto x AI?* | https://saneel.xyz/collections/genesis-i | 2025-07-24 | The 2024 crypto×AI wave was mostly vaporware or AI bolted onto crypto product patterns; asks what could only exist by merging both. | I/opinion |
| 37 | Sreeni, *HYPERSPECUL(A)T(I)ON (GENESIS II)* | https://saneel.xyz/collections/hyperspeculation-genesis-ii | 2025-09-03 | AI as market engineer, player, and interface for speculation. | I/opinion |
| 38 | Sreeni, *Permanence Is the Rarest Asset Class* | https://saneel.xyz/collections/permanence-is-the-rarest-asset-class | 2026-05-12 | As intelligence gets cheap, durable cultural assets gain value. | opinion |
| 39 | Sreeni, About page | https://saneel.xyz/about/ | 2026 | Founding team at Ritual (AI infra); investor at Accomplice; now building agentic systems with companies; UC Berkeley M.E.T. | P |
| 40 | Messari / theorg (Accomplice, Ritual) | https://messari.io/person/saneel-sreeni ; https://theorg.com/org/ritual-1/org-chart/saneel-s | — | Corroborates identity: Accomplice partner/investor, Ritual founding member. | S |

## Older takes (Internet Archive) and style references

| # | Source | URL | Date | What it says | Rel. |
|---|---|---|---|---|---|
| 41 | Andreessen, *Why Software Is Eating the World* (WSJ; a16z mirror) | https://web.archive.org/web/20230107205620/https://a16z.com/2011/08/20/why-software-is-eating-the-world/ | 2011-08-20 | Software companies take over physical industries (Amazon vs Borders). | I |
| 42 | Huang & Grady (Sequoia), *Generative AI: A Creative New World* | https://web.archive.org/web/20230102080423/https://www.sequoiacap.com/article/generative-ai-a-creative-new-world/ | 2022-09 | Billions of knowledge workers could be ≥10% more productive; GPT-3 credited as co-author. | I |
| 43 | Graham, *Write Simply* | https://web.archive.org/web/20221219060714/http://paulgraham.com/simply.html | 2021-03 | Style reference: plain style; "fancy writing" can conceal a lack of ideas. Not cited in the paper. | style |

## Who is "saneel sreeni"?

Confirmed: **Saneel Sreeni** (X: @sanlsrni, site saneel.xyz). Founding team at Ritual (infrastructure for autonomous intelligence), investor at Accomplice, now building agentic systems with companies (rows 36–40). Writes on crypto × AI and speculation. Voice notes used for this essay: states a thesis plainly and early, frames it as a contrast, leans on specific numbers, short punchy closing lines, willing to call a hyped category "vaporware".
