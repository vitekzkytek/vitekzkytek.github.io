---
title: "Occupational licensing — AI for deregulation"
date: 2026-06-01
weight: 10
summary: "AI agents that read the law of 48 jurisdictions and mapped entry barriers in 53 professions — work that would take human researchers years."
---

Roughly one in five workers in the US and the EU needs a state licence to do their job. Nobody really knows what those licences require across countries. The best existing datasets took teams years and cover a single country. So, together with Jakub Mirovský, Karolína Hájková and Štěpán Růt, we set out to do it with AI agents instead of human coders. It is the first AI-driven deregulation project in Czechia, and collecting the data alone started a reform discussion inside the government.

**<a href="/regulated-professions-explorer/" target="_blank" rel="noopener">→ Explore the data in the interactive explorer</a>**

**<a href="https://arxiv.org/abs/2612.33717" target="_blank" rel="noopener">→ Read the paper on arXiv</a>**

### What we built

An agentic pipeline: give it a profession and a country, and it searches the web in the local language, reads the legislation and returns structured data on which licences exist, what it takes to get one, and which activities only licence holders may do. A separate model turns the agent's report into data and may not add anything from its own knowledge, so every value traces back to a statute.

{{< inline-svg "images/licensing/pipeline.svg" >}}

In one run of about 16 hours it covered **53 professions in 48 jurisdictions**: the whole EU, 15 other OECD countries and 6 US states. That is 2,544 profession × country pairs, 6,451 regulatory regimes and over 20,000 reserved activities. The run cost about USD 2,000, under a dollar per pair. The latest edition of License to Work, a US study of 102 occupations, took over two years of manual work.

To know whether to trust it, we built a benchmark by hand: 18 profession × country pairs checked against primary sources, turned into 300 evaluation questions. With Claude Sonnet 5.5 the tool answers **90 %** of them correctly. It found every expected regime and gets the mechanism of regulation right in 95 % of cases. Details such as qualification tracks, reserved activities and other entry requirements land between 84 and 92 %. Three GPT-6 models we also tested scored 72–84 %.

### What it found

- **Czechia licenses almost everything.** At least part of 52 of the 53 professions needs a licence, as in Austria, Croatia, Italy and Slovakia. Only Türkiye licenses all 53. Ireland licenses the fewest (66 %), followed by Chile, the Netherlands, Estonia and Sweden.
- **The old Habsburg map still shows.** Austria, Czechia, Slovakia, Hungary, Croatia and Slovenia all license 49–52 professions. The Nordic and English-speaking countries sit at the bottom.
- **Some professions are licensed everywhere, others almost nowhere.** Doctors, lawyers or teachers are at least partly licensed in all 48 jurisdictions. Hairdressers in 58 % of them, chimney sweeps in 42 % and textile crafts in 21 %.
- **The same licence means different things.** An architect is mandatory above 40 m² in Wallonia but only above 600 m² in Ontario. Legal advice is an open market in Poland, the Nordics and the UK. In Czechia only advocates may give it.

### What I learned

**The data model is the real research decision.** Finding the law works surprisingly well: while building the benchmark, the tool kept finding things our annotators had missed. The hard part is fitting messy law into abstract categories. Is the German *Approbation* for doctors discretionary, or a right once you meet the conditions? The more detailed the model, the more such calls the tool has to make.

**We are aiming at a moving target.** Much of the detailed schema was there to push weaker models to look for the right things. As models get better, less structure may work better, with the hard classification left for later.

**The benchmark is worth as much as the data.** Without it nothing the agents produce can be trusted. It also outlives the dataset, because every new model can be tested against it.

**Policy needs candidates, not perfect data.** The data points to what could be simplified. Only the final recommendation has to be checked by hand.

The same approach should work wherever the information is online and the output can be defined: product rules, building permits, subsidies, or gold-plating of EU law.

### Links

- Macháček, V., Hájková, K., & Růt, Š. (2026). *Automated Collection of Data on Occupational Regulation Using AI Agents.* [arXiv:2612.33717](https://arxiv.org/abs/2612.33717)
- <a href="/regulated-professions-explorer/" target="_blank" rel="noopener">Regulated professions explorer</a> — interactive visualisation of the data
- [Dataset on Zenodo](https://doi.org/10.5281/zenodo.25398110) — all 2,544 pairs with the agents' research reports, the codebook and the benchmark
- [Source code](https://code.gov.cz/vladni-analyticky-utvar/antibyro/regulovane-profese) — the whole pipeline is open source on code.gov.cz
