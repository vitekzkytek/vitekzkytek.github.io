---
title: "Rachael — multi-agent behavioural simulation"
date: 2025-03-01
weight: 50
summary: "A side project: LLM-driven agents with memory, personality, money and relationships. First scenario: four members of a fictional country's elite react to a political crisis."
---

Economists model people with a few equations. Real people have families, debts, grudges and bad days. Can a language model fill that gap, and let behaviour emerge from a person's life instead of from rules? Rachael is my attempt to find out: a multi-agent simulation framework built from scratch, inspired by Park et al.'s *Generative Agents* (2023). Its motto is "life first, modelling second".

### What an agent is made of

Each agent is a person with a full life, and every decision runs through a language model that sees it:

- **a profile**: age, family, job, education, hobbies, and personality on the Big Five scale
- **deep attributes**: core values, long-term goals, how they handle stress and make decisions
- **memory**: everything the agent does or hears goes into a vector store and comes back when it is relevant, with older memories fading
- **wellbeing**: needs ordered like Maslow's pyramid, from physical to growth, which decay over time and push the agent to act
- **money**: assets with their liquidity and risk of seizure, income, expenses and loans
- **relationships**: who they know, how they feel about them, and the history between them
- **plans** from a year down to the day, which they rewrite when things change

The agents move between places, read the news, and talk to each other in conversations that the model writes for both sides. Each one knows only what it was told.

### First scenario: a crisis in Astoria

Astoria is a fictional oil state with a strong president, appointed governors, Western sanctions and a budget crisis. Four agents start with their own memories, assets and fears:

- **Elena Rivera**, the president for 15 years, whose daughter studies in Switzerland
- **Robert Hayes**, the defence minister, whose logistics company is on a secret list for nationalisation
- **William Anderson**, a mining magnate whose company is the largest private employer, with assets in London and Switzerland
- **Antonio Silva**, a popular regional governor, appointed by Rivera but drifting away from her

Nobody tells them what to do. In the run saved in the repository, Hayes moves his assets offshore and sounds out generals he went to the academy with. Anderson presses Rivera for information and calls his lawyers in London. Rivera orders her head of security to investigate Hayes. Silva looks into regional autonomy laws. Soon Hayes, Anderson and Silva are circling a loose alliance against the president, and each of them hides their real intentions from the others.

The plot is fiction, but the behaviour is recognisable: protect assets and family first, test loyalties, trade information, keep options open.

### What I learned

**Depth beats instructions.** Agents behave convincingly when they have a rich past, not when the prompt tells them how to behave.

**Ordinary life is the hard part.** A crisis gives an agent obvious reasons to act. Making one go shopping for groceries is harder, because nobody decides that out of a need. It comes from noticing the fridge is empty.

**It needs a way to look inside.** Logs of thousands of model calls are unreadable, so the repository includes a dashboard that shows each agent's decisions, plans, conversations and wellbeing over time.

The same framework could test how people react to a new policy, a price change or a reorganisation before it happens. That is where I would like to take it.

### Links

- [Source code](https://github.com/vitekzkytek/Rachael) on GitHub (Python), including the Astoria scenario and the log of one run
