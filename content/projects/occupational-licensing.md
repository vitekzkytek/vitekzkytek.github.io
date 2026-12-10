---
title: "Occupational licensing — AI for deregulation"
date: 2026-06-01
weight: 10
draft: true
summary: "AI agents that read the law of 48 jurisdictions and mapped entry barriers in 53 professions — work that would take human researchers years."
---

Roughly one in five workers in the US and the EU needs a state licence to do their job. Nobody really knows what those licences require across countries. The best existing datasets took teams years and cover a single country. So we set out to do it with AI agents instead of human coders. It is the first AI-driven deregulation project in Czechia, and collecting the data alone started a reform discussion inside the government.

**<a href="/regulated-professions-explorer/" target="_blank" rel="noopener">→ Explore the data in the interactive explorer</a>**

### What we built

An agentic pipeline: give it a profession and a country, and it searches the web in the local language, reads the legislation and returns structured data on which licences exist, what it takes to get one, and which activities only licence holders may do. A separate model turns the agent's report into data and may not add anything from its own knowledge, so every value traces back to a statute.

![How one profession × country pair is processed](/images/licensing/pipeline.svg)

In one run of about 16 hours it covered **53 professions in 48 jurisdictions**: the whole EU, 15 other OECD countries and 6 US states. That came to 6,451 regulatory regimes and over 20,000 reserved activities.

To know whether to trust it, we built a benchmark from primary sources by hand. The tool gets the structure of regulation almost perfectly right and answers **84 %** of all evaluation questions correctly. It is weakest on fine details such as exam fees.

### What it found

![How each profession is regulated in each jurisdiction](/images/licensing/heatmap.png)
*How 53 professions are regulated in 48 jurisdictions (<a href="/regulated-professions-explorer/" target="_blank" rel="noopener">explore interactively</a>). Dark blue: licence only; light blue: licensed core with an open fringe; orange: registration or certification only; grey: unregulated. Czechia is outlined.*

- **Czechia licenses almost everything.** At least part of 52 of the 53 professions needs a licence, and getting one takes longer than the median abroad.
- **The same licence means different things.** An architect is mandatory above 40 m² in Wallonia but only above 600 m² in Ontario. Legal advice is an open market in Poland, the Nordics and the UK. In Czechia only advocates may give it.

### What I learned

**The data model is the real research decision.** Most errors came from fitting messy law into abstract categories, not from failing to find it. More detail buys finer comparisons and costs reliability.

**The models move faster than the project.** In May no model found one tricky Czech licence. By December all but the weakest did. Detailed scaffolding that weaker models needed may soon get in the way.

**The benchmark is worth as much as the data.** Without it nothing the agents produce can be trusted. It also outlives the dataset, because every new model can be tested against it.

**Policy needs candidates, not perfect data.** The data points to what could be simplified. Only the final recommendation has to be checked by hand.

The same approach should work wherever the information is online and the output can be defined: product rules, building permits, subsidies, or gold-plating of EU law.

### Links

- <a href="/regulated-professions-explorer/" target="_blank" rel="noopener">Regulated professions explorer</a> — interactive visualisation of the data
- [Source code](https://code.gov.cz/vladni-analyticky-utvar/antibyro/regulovane-profese) — the whole pipeline is open source on code.gov.cz
