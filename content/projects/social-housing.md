---
title: "Social housing reform"
date: 2024-06-01
weight: 25
summary: "A simulation model of housing need and the cost–benefit analysis behind the Czech Housing Support Act, passed in 2025."
---

Some 67,500 Czech households are in housing need. They live in hostels, in overcrowded or unfit flats, or have no home at all. For years the debate on social housing was stuck on one question: is it worth the money? For the Housing Support Act (*zákon o podpoře bydlení*) we built a model that answers it. Our team, the government's analytical unit at the Office of the Government, produced the whole cost–benefit analysis in the act's regulatory impact assessment and advised the Ministry for Regional Development on how to design the act.

### The model

A simulation that follows households in housing need year by year, from 2025 to 2039. It starts from the 67,500 households of today and adds 9,100 more who fall into housing need each year. Some households have mostly financial trouble. Others have debts, addictions or disabilities on top, and landlords see them as risky.

Each year households wait in a queue for help. Depending on the policy mix, they can get:

- **soft tools**: counselling at a new contact point in each district, or an emergency cash benefit
- **housing**: a municipal flat, or a private flat whose landlord gets a guarantee against unpaid rent and damage
- **housing assistance**: a social worker on top of either, which makes failure less likely

Help can work or fail. A household that fails goes back to the queue, and the longer it stays there, the harder its case gets. Flats are scarce, so the model matches households to the flats that actually enter the system each year. Every parameter comes from Czech data or from evaluations of existing programmes, always on the conservative side.

The model compares four policy options. The act as proposed uses all the tools together. The others use counselling and social work only, housing only, or nothing new at all.

<figure class="chart">
<figcaption>Households in housing need under each policy option, 2025–2039</figcaption>
<img src="/images/housing/households.png" alt="Line chart: households in housing need from 2025 to 2039. With no reform the number grows from 67,000 to 81,000. Housing only reaches 71,000, counselling and social work only 51,000, the act with all tools 42,000, and the act with twice as many flats 32,000.">
</figure>

- **Without reform, housing need grows**, from 67,000 to 81,000 households by 2039.
- **The act halves it** compared with doing nothing, to about 42,000 households.
- **Neither half works alone.** Flats without social work fail too often. Counselling without flats cannot help the hardest cases.
- **Flats are the bottleneck.** If twice as many flats enter the system, housing need falls to 32,000.

### The cost–benefit analysis

Housing need is expensive for the state. People without a stable home are sicker, call ambulances and end up in hospital more often, and their children are more often placed in foster care. We counted only these direct costs to public budgets. We took them from the most conservative Czech estimate (Czech Priorities, 2021), which rests on studies with a credible causal design. It comes to about CZK 2.5 bn a year, or over CZK 20,000 per person in housing need. Costs to children's education, quality of life or crime are left out, so the benefits are understated.

<figure class="chart">
<figcaption>Yearly public costs: running the system plus the costs of housing need (CZK)</figcaption>
<img src="/images/housing/costs.png" alt="Line chart: yearly public costs from 2025 to 2039. With no reform they rise from 3.1 to 4.0 billion CZK. With the act they start at 4.1 billion, fall below the no-reform line around 2032 and reach 3.2 billion in 2039.">
</figure>

- **The act pays for itself.** It costs about CZK 1 bn a year more at the start. Around 2032 the savings catch up, and by 2039 the state saves almost CZK 1 bn a year.
- **Over 15 years it is close to free.** In present value the act costs CZK 43.1 bn against CZK 41.0 bn for doing nothing. That is CZK 2.1 bn to halve housing need.

### Why I think it mattered

Parliament passed the act in 2025. An earlier social housing bill had stalled in parliament in 2017 and died at the end of the term. The model was not the only reason, and its effect is hard to prove. But it changed the question. Instead of "can we afford social housing?" the debate became "which mix of tools works, and what does it cost?".

The model is also simple to run with different inputs, so we could answer "what if" questions while the act was being negotiated. Once the system runs, it will be recalibrated on real data.

### Links

- [Source code of the model](https://github.com/vitekzkytek/SocialHousingModel) on GitHub (Python)
- [Regulatory impact assessment](https://www.psp.cz/sqw/text/orig2.sqw?idd=243048) (PDF, in Czech) — the model and the CBA are in chapters 4 and 5
- [The bill in parliament](https://www.psp.cz/sqw/historie.sqw?o=9&t=729) (in Czech), parliamentary print 729
