# Follow the Prompt: how AI works (10-part series, KMJM Explains)

Research date: 2026-11-29. Series runs Mon 30 Nov to Wed 9 Dec 2026, one episode a day.
Source of truth for the daily run. Facts below were opened and checked on the pages linked; re-read any quote on its page before putting it on screen, and re-check anything marked (changes fast).

## The idea

Milo types ONE question into an AI chatbot: **"Why is the sky blue?"** Every episode follows that same question one layer deeper into the machine that answers it. The question is shown as a glowing speech bubble that shrinks into numbers as it goes deeper. Each episode ends with the question being pulled to the next stop, which is the built-in hint for the next video.

Do NOT use the old hook / twist / secret / truth structure for this series. Use the six beats below.

## Episode format: six beats, 55-60 s, 135-150 words (hard cap 62 s)

1. Recap (0-4 s): Milo says where the question was last time, in one line. Episode 1 opens cold with the question.
2. Arrival (4-9 s): "STOP N OF 10" sign (inside the central safe area, never the top 300 px); the question bubble lands at the new place; Milo reacts.
3. The thing (9-25 s): cutaway of the object at a believable scale, one comparison a viewer can picture.
4. The number (25-40 s): ONE verified figure counted up on screen with a small source tag such as "Nvidia, Jan 2026" (central area).
5. The catch (40-52 s): the thing most people get wrong (use the "avoid" list below).
6. The handoff (52-60 s): the question bubble is pulled to the next stop; Milo says the teaser line and asks one comment question about today's stop. Episode 10 has no teaser.

Recurring visuals: the question bubble; a ten-dot progress strip in the safe area; one colour accent per stop. Episodes 6 and 7 are labelled FLASHBACK (the bubble waits in the corner while Milo tells the backstory). Company names appear as text labels only, never logos. Vary the backdrops between Milo shots (lab, office, newsroom, stage, space with neon or night lighting); do not put every Milo shot in the same room.

## Episode map

| # | Slug | Stop | Key verified fact | Teaser line into the next episode |
| --- | --- | --- | --- | --- |
| 1 | tokens | Your phone: words become numbers | Text is cut into tokens, about 3/4 of an English word each; each token becomes a list of numbers | "Those numbers are headed for a building you have never seen." |
| 2 | data-center | The data center | About 415 TWh, ~1.5% of world electricity in 2024; ~945 TWh (just under 3%) projected for 2030; biggest AI campus now ~1.25 GW (Epoch estimate) | "Inside, one chip is waiting, and it only knows how to multiply." |
| 3 | gpu | The GPU (Nvidia) | A GPU runs thousands of threads at once; neural networks are mostly matrix multiplication; Rubin has 336 billion transistors (Nvidia claim) | "The chip is fast, but it is starving. It cannot get data quickly enough." |
| 4 | memory | The memory (SK hynix, Samsung, Micron) | HBM stacks memory layers beside the GPU, ~2.8-3.3 TB/s per stack; each generated word needs the model read from memory | "The numbers finally meet the model. Its big trick is called attention." |
| 5 | attention | Attention (the transformer) | "Attention Is All You Need", 12 June 2017, eight authors; a word is understood by scoring the words around it | "But who taught it anything? Tomorrow: a flashback." |
| 6 | training | FLASHBACK: training | Llama 3.1 405B: 405B parameters, ~15 trillion tokens, over 16,000 H100 GPUs | "All that training ran on chips someone had to build. Tomorrow: the factory." |
| 7 | chip-factory | FLASHBACK: the chip factory (TSMC, ASML, Samsung) | Nvidia designs, TSMC makes: 72.5% of top-10 foundry revenue in Q2 2026; EUV light = tin droplets hit by lasers 50,000 times a second | "Back to the present. The model is ready, and it answers one word at a time." |
| 8 | one-word-at-a-time | One word at a time | The model predicts the next token, picks one, repeats | "Sometimes it picks a word that sounds right and is wrong." |
| 9 | hallucination | Why it makes things up | Training and tests reward guessing over saying "I don't know" (Sept 2025 paper) | "The answer is nearly ready, and the building has been working hard. How hard?" |
| 10 | the-bill | The answer and the bill | Median Gemini prompt 0.24 Wh (Google); Nvidia rack ~120-132 kW vs ~9 kW typical rack; answer to the question (Rayleigh scattering, check NASA) | No teaser. Finale: "Which stop did you like most?" |

## Verified fact bank (opened 2026-11-29)

Episode 1
- OpenAI: 1 token ~ 4 characters ~ 3/4 of an English word (English rule of thumb): https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them
- Embedding = a list of numbers for an item: https://developers.google.com/machine-learning/crash-course/embeddings

Episode 2
- IEA (Apr 2025): data centres ~415 TWh, ~1.5% of global electricity in 2024; Base Case ~945 TWh, just under 3%, in 2030. 415 TWh covers ALL data centres: https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai
- IEA (Apr 2026): data centre electricity use rose 17% in 2025: https://iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions
- Epoch AI (updated 27 Nov 2026): estimated IT power, Colossus 2 ~1.25 GW operating; these are estimates, not company figures: https://epoch.ai/graphs/largest-ai-data-centers-by-power-capacity

Episode 3
- Nvidia: a CPU has a few cores, a GPU handles thousands of threads at once (2009 post; do NOT say "thousands of cores" and cite it): https://blogs.nvidia.com/blog/whats-the-difference-between-a-cpu-and-a-gpu/
- Nvidia docs: matrix multiplication (GEMM) is a basic building block of neural networks: https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html
- Rubin (Nvidia claims, 5 Jan 2026): 336 billion transistors, 288 GB HBM4, 50 PFLOPS NVFP4 inference: https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/
- Nvidia Q3 FY27 release (17 Nov 2026): Vera Rubin NVL72 "has shipped" (say "began shipping in the second half of 2026"): https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm
- xAI Colossus: 100,000 Hopper GPUs (Oct 2024): https://nvidianews.nvidia.com/news/spectrum-x-ethernet-networking-xai-colossus . Safe line: "frontier clusters have used 100,000+ GPUs since 2024".
- Alternatives in one line: Google TPU Ironwood (https://docs.cloud.google.com/tpu/docs/tpu7x), AMD Instinct MI355X (https://www.amd.com/en/products/accelerators/instinct/mi350/mi355x.html)

Episode 4
- Memory wall: over 20 years server compute grew ~60,000x, DRAM bandwidth ~100x (Gholami et al., 2024): https://arxiv.org/html/2403.14123v1 . "Each word needs the whole model read from memory" is a simplification (true for dense models at small batch sizes, not mixture-of-experts); say "essentially the whole model".
- HBM4 (Samsung, 12 Feb 2026): up to 3.3 TB/s per stack, 24-36 GB at 12 layers: https://news.samsung.com/global/samsung-ships-industry-first-commercial-hbm4
- HBM4 (Micron, 16 Mar 2026): 36 GB 12-high, over 2.8 TB/s: https://www.tomshardware.com/pc-components/dram/micron-enters-high-volume-production-of-hbm4-for-nvidia-vera-rubin
- SK hynix Q3 2026 results (28 Oct 2026): HBM4 shipments began in earnest, expected to pass HBM3E in Q4 2026 (changes fast): https://news.skhynix.com/en/q3-2026-business-results/
- SK hynix 56.4% of HBM revenue in Q1 2026 (IDC, in SK hynix SEC filing): https://www.sec.gov/Archives/edgar/data/0002120882/000119312526299963/d32785d424b4.htm . Safe: "roughly half or more for SK hynix, Samsung rising".
- Memory per GPU: Blackwell Ultra 288 GB HBM3E, 8 TB/s (https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era); Rubin 288 GB HBM4, say "about 20 TB/s".

Episode 5
- "Attention Is All You Need", arXiv 12 June 2017, eight authors (Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin): https://arxiv.org/abs/1706.03762
- Google Research blog (31 Aug 2017), "bank" and "river" example: https://research.google/blog/transformer-a-novel-neural-network-architecture-for-language-understanding/ (re-read the wording before quoting). Do not claim the authors' employers.

Episode 6
- Llama 3.1 405B: 405B parameters, ~15 trillion tokens, over 16,000 H100 GPUs, 30.84M H100 GPU-hours: https://ai.meta.com/blog/meta-llama-3-1/ and https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md
- Epoch AI estimates (not company figures): largest-run cost growing ~2.4x a year; Llama 3.1 405B ~$50M: https://epoch.ai/data-insights/cost-trend-large-scale
- Backpropagation (Rumelhart, Hinton, Williams, Nature 1986): adjusts connection weights to shrink the gap between output and target: https://ui.adsabs.harvard.edu/abs/1986Natur.323..533R/abstract . The "dials" picture is our metaphor.
- Post-training (InstructGPT, 2022): human-written examples, then human rankings and RLHF: https://arxiv.org/abs/2203.02155

Episode 7
- Nvidia 10-K (FY ended 25 Jan 2026): "We utilize a fabless and contracting manufacturing strategy"; foundries include TSMC and Samsung; uses CoWoS packaging: https://sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
- TSMC 72.5% of top-10 foundry revenue, Samsung 5.9%, Q2 2026 (TrendForce, 9 Sep 2026): https://www.trendforce.com/presscenter/news/20260909-13225.html . Say "roughly 7 in 10 contract-made chips".
- TSMC 3Q26 mix: 3 nm 33%, 5 nm 28%, 2 nm 8% of wafer revenue (this is revenue mix, not market share): https://investor.tsmc.com/english/encrypt/files/encrypt_file/reports/2026-10/526b65af7305df2dde6b9ece6812b1fdf1e49f9b/3Q26%20EarningsRelease.pdf
- EUV (ASML): 25-micron tin droplets, flattened by a weak laser pulse then vaporized by a stronger one, 50,000 times a second, 13.5 nm light: https://www.asml.com/en/technology/lithography-principles/light-and-lasers
- ASML is the only maker of EUV machines; ~$250M each, up to ~$400M for High-NA (press estimates, Reuters Jan 2026 and MIT Technology Review Jun 2026): https://finance.yahoo.com/news/explainer-250-million-asml-printer-050227041.html , https://www.technologyreview.com/2026/06/23/1138837/asml-400-million-dollar-machine-powering-future-of-chipmaking/amp/
- Node names are not measurements ("7 nm" chips had 15 nm gate lengths, IEEE Spectrum 2020): https://spectrum.ieee.org/amp/experts-invent-a-new-way-to-track-semiconductor-technology-2650279895
- Samsung and Intel: Samsung 2 nm in mass production since Q4 2025 (yields unconfirmed, do not quote a yield); Intel 18A ramping (do not quote yields).
- Packaging bottleneck: Nvidia, Google, AMD and Amazon used over 90% of CoWoS and HBM supply in 2025, Nvidia ~60% of CoWoS (Epoch AI, 12 Mar 2026): https://epoch.ai/data-insights/ai-chip-supply-chain-constraints
- Scale: Cerebras WSE-3 has 4 trillion transistors (2024): https://www.cerebras.ai/press-release/cerebras-announces-third-generation-wafer-scale-engine ; a human body has ~30 trillion cells (https://pmc.ncbi.nlm.nih.gov/articles/4991899). Do not use a Milky Way star comparison unless sourced.

Episode 8
- Models are trained "to predict the next token of a textual sequence" (Llama 3 paper, https://arxiv.org/abs/2407.21783; GPT-4 report, https://arxiv.org/abs/2303.08774). The probabilities-pick-repeat loop is explanatory wording, not a quote.

Episode 9
- Kalai, Nachum, Vempala, Zhang, "Why Language Models Hallucinate" (arXiv 4 Sep 2025): training and evaluation reward guessing over admitting uncertainty; one cause, not the only one: https://arxiv.org/abs/2509.04664 and https://openai.com/index/why-language-models-hallucinate/

Episode 10
- Google (Aug 2025): median Gemini text prompt 0.24 Wh, 0.26 mL water (Google's own estimate, text prompts only): https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference
- Sam Altman (10 Jun 2025): average query ~0.34 Wh (a blog aside with no method): https://blog.samaltman.com/the-gentle-singularity
- Rack power: GB200 NVL72 ~120 kW (The Register, Mar 2024) up to 132 kW (DCD); typical rack nearly 9 kW (Uptime Institute 2025 survey): https://www.theregister.com/on-prem/2024/03/21/a-closer-look-at-nvidias-120kw-dgx-gb200-nvl72-rack-system/912087 , https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2025.Annual.Survey.Report.pdf?version=0
- The sky answer (air scatters blue light more than red, Rayleigh scattering): verify against NASA before use.

## Claims to AVOID (wrong, outdated or unprovable)

- "TSMC makes 90% of all chips" / "92% of advanced chips": use "roughly 7 in 10 contract-made chips".
- One exact Nvidia market share: say "analyst estimates put Nvidia at roughly 80-90% of AI accelerators, though definitions vary".
- Rubin at 22 TB/s: say "about 20 TB/s".
- "Samsung is locked out of Nvidia" or "Samsung has overtaken SK hynix": say Samsung is a shipping HBM4 supplier behind SK hynix.
- Market values, stock moves, leadership news (change daily; an unverified headline about an Nvidia CEO resignation was excluded).
- "A ChatGPT query uses 10x a Google search" and "a bottle of water per query".
- "AI uses 1.5% of the world's electricity": the 1.5% is all data centres.
- Parameter counts of closed models (GPT-4 "1.8 trillion"): not disclosed. Only Llama and GPT-3 have official counts.
- Planned campuses as built ones (Meta Hyperion 5 GW, Stargate totals).
- "The AI understands like a human" / "looks up the answer": say "it learns patterns in text and writes one word at a time".
- Samsung or Intel chip yield percentages.
