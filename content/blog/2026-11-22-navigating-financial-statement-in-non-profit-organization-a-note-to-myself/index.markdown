---
title: "Navigating Financial Statement of Non-Profit Organization - My Messy Notes"
author: Ken Koon Wong
date: '2026-11-26' 
slug: nonprofit-financial-statement
categories:
- financial statement
- nonprofit
- hospital
- fitch
- moodys
- days cash on hand
tags:
- financial statement
- nonprofit
- hospital
- fitch
- moodys
- days cash on hand
excerpt: "Nonprofits don't have EPS or buybacks, so how do we tell if one is doing well? 🤔 A follow-up to my first financial statement note: 9 metrics in 4 domains (profitability, liquidity, debt, assets), the math, the Fitch/Moody's medians, and 5 big hospital systems side by side. Baby steps, part 2! 🏥" 
---

> Nonprofits don't have EPS or buybacks, so how do we tell if one is doing well? 🤔 A follow-up to my first financial statement note: 9 metrics in 4 domains (profitability, liquidity, debt, assets), the math, the Fitch/Moody's medians, and 5 big hospital systems side by side. Baby steps, part 2! 🏥

![](all-domains.png)

<!-- EDIT: personalize -->
## Motivations
After my [first financial statement note](https://www.kenkoonwong.com/blog/financial-statement/), I got curious, how do we know if a nonprofit is doing well? There's no stock price, no EPS, no buybacks, and "profit" isn't even the goal. Turns out most of my Buffett-style metrics don't translate! Or do they? 🤔 Rating agencies like Fitch and Moody's look at a different set of numbers, mostly to answer one question: can this organization keep its doors open and pay back what it borrowed? Let's learn what those numbers are, why they matter, and see how five hospital systems stack up. Let's go!

## Disclaimer
*This is purely educational and a note to myself. I am not a financial advisor or a credit analyst. If you spot an error, please let me know! Only a handful of metrics are covered here. Also, big help from Claude code and OpenAI to obtain some of these public data*

## Objectives:
- [What's Different About Nonprofits?](#different)
- [Where Is The Data?](#data)
- [Profitability](#profit)
- [Liquidity](#liquidity)
- [Debt](#debt)
- [Assets](#assets)
- [Thresholds At A Glance](#thresholds)
- [Literature](#lit)
- [Limitations](#limit)
- [Opportunities For Improvement](#opportunities)
- [Lessons Learnt](#lessons)

## What's Different About Nonprofits? {#different}
> TL;DR: same three statements, some different names

| For-profit | Nonprofit |
|---|---|
| Income statement | Statement of operations, statement of functional expanses, statement of activities, profit and loss statements|
| Balance Sheet | consolidated balance sheet, statement of financial position |
| cash flow | cash flow |

Assets = Liabilities + Net Assets. Same equivalent exchange, just no shareholders. 😅

A nonprofit hospital still needs a surplus. It's not paid out to anyone, it's how the hospital replaces an machine, renovates a building, or survives a bad year. So the questions shift from "how much can owners earn?" to:

1. **Profitability** – does running the hospitals make or lose money?
2. **Liquidity** – how big is the cash cushion?
3. **Debt** – how heavy is the borrowing, and can earnings carry it?
4. **Assets** – are buildings and equipment being kept up?

To make things a bit simpler, we'll remove investment income or relief grants.

## Where Is The Data? {#data}
Hospital systems publish **audited consolidated financial statements**, either on their own websites or through state agencies that require hospitals to file them. I picked five  US nonprofit hospital systems with complete public data for FY2016–2025 and labelled them **System A to E**. This is when Claude and OpenAI is helpful in parsing through the pdfs. Please take these numbers as educational opportunity. I cannot attest the accuracy of these numbers. 





## Profitability {#profit}
> TL;DR: are the hospitals themselves making a surplus? 

**Operating Margin**: what's left from each dollar of operating revenue after paying operating expenses. These are from `income statement` aka `statement of operation`, `statement of functional expanses`, `statement of activities`, `profit and loss statements`.

`$$\text{Operating Margin} = \frac{\text{Operating Revenue} - \text{Operating Expenses}}{\text{Operating Revenue}}$$`

Fitch's FY2025 median: **1.5%**. Yikes, 1.5%!?! Hospitals run on razor-thin margins. Compare that with the >10% I used for companies last time. 😬 And this median margin changes yearly, not a heuristic like we built previously. 




![](https://www.hfma.org/wp-content/uploads/2026/08/MarginImprovement_FF081226_7638e0.jpg)
Wow, how did Fitch generate these numbers? If you know a good article, please send it my way!

**Operating EBIDA Margin**: operating cash earnings before paying for buildings (depreciation) and loans (interest). This is the money available to reinvest and repay debt.

`$$\text{EBIDA Margin} = \frac{\text{Operating Income} + \text{Depreciation} + \text{Interest}}{\text{Operating Revenue}}$$`




Moody's FY2025 median: **5.9%** ([Becker's](https://www.beckershospitalreview.com/finance/nonprofit-hospital-profitability-softened-in-2025-10-notes-from-moodys/)). We'll use this as a heuristic on our graph.

**Labor Cost % of Revenue**: 

`$$\text{Labor \%} = \frac{\text{Salaries, Wages and Benefits}}{\text{Operating Revenue}}$$`



No public median that I could find. But from the ratio, we probably don't want it to be too high. 

![](profitability.png)
Wow, interesting! System B and D are doing pretty good in 2025, both well above the Fitch and Moody's medians. System D especially: it's the only one that never dipped below the 1.5% median, even in 2020 and 2022, and its labor cost % is the same as everyone else's, so it's not winning by paying people less. System A and E sit right around the median, and System C is thin at 0.6%, but it has been thin and steady for 10 years.


## Liquidity {#liquidity}
> TL;DR: if revenue stopped tomorrow, how long could the hospital keep paying its bills?

**Days Cash on Hand**:

`$$\text{Days Cash} = \frac{\text{Cash} + \text{Unrestricted Investments}}{(\text{Operating Expenses} - \text{Depreciation}) / 365}$$`



This should be pretty straightforward. How many days will an organization be able to pay if for some reason there is no income. Fitch's FY2025 median: **212 days** ([here](https://www.hfma.org/fast-finance/fitch-medians-10-things-to-know/)). These statements came from `balance sheet` aka `consolidated balance sheet`, `statement of financial position` 

**Cash to Debt**: could cash on hand pay off all long-term debt?

`$$\text{Cash to Debt} = \frac{\text{Cash} + \text{Unrestricted Investments}}{\text{Long-term Debt}}$$`


Fitch's FY2025 median: **188%**. Above 100% means cash alone could repay the debt.

![](liquidity.png)

Wow, looks like System B is pretty solid here. The interesting question is, what if the organization is below Fitch's median? Does that matter if an organization can still survie 200 days, and able to pay off debt? 🤷‍♂️

## Debt {#debt}
> TL;DR: how much of the system is funded by borrowing, and can earnings carry the payments?

**Debt to Capitalization**: share of funding that's borrowed vs. built up from past surpluses.

`$$\text{Debt to Cap} = \frac{\text{Long-term Debt}}{\text{Long-term Debt} + \text{Net Assets Without Donor Restrictions}}$$`


Fitch's FY2025 median: **28.9%**. We essentially want this to be lower, right? 

**Debt Service Coverage (DSC)**: how many times over operating cash earnings cover the year's debt payments.

`$$\text{DSC} = \frac{\text{Operating EBIDA}}{\text{Principal Paid} + \text{Interest Paid}}$$`


And we want this to be high. Let's use 2X for this.

![](debt.png)
Essentiall these 2 metrics will tell us if an organization borrows quite a bit or not and also what proportion of earnings before debt and amortization (EBIDA) covers debt (notice no T here, no Tax). 


## Assets {#assets}
> TL;DR: are buildings and equipment being replaced as fast as they wear out?

**Average Age of Plant**: roughly how old the buildings and equipment are, in years.

`$$\text{Age of Plant} = \frac{\text{Accumulated Depreciation}}{\text{Annual Depreciation Expense}}$$`


Can't find a threshold, let's set around **12 years** or less. Rising = falling behind. Many old buildings = lots of maintenance (e.g. inefficiency cooling/heating -> big repairs + big services when broken etc).

**CapEx to Depreciation**: is it investing (on property, plant, and equipment - not portfolio investment) faster than its assets wear out?

`$$\text{CapEx to Depreciation} = \frac{\text{Capital Expenditures}}{\text{Depreciation Expense}}$$`



Rule of thumb: at least **1.0x**. Fitch's FY2025 median was **142.7%** (1.43x). Below 1 usually means spending less than asset wears out, so plant is shrinking and age. Around 1 means maintaining. Above 1 means modernizing. 

![](assets.png)


## Thresholds At A Glance {#thresholds}

| Domain | Metric | Benchmark | Caution when | Source |
|---|---|---|---|---|
| Profitability | Operating Margin | 1.5% | below | Fitch FY2025 median |
| Profitability | Operating EBIDA Margin | 5.9% | below | Moody's FY2025 median |
| Profitability | Labor % of Revenue | – | – | no published median |
| Liquidity | Days Cash on Hand | 212 days | below | Fitch FY2025 median |
| Liquidity | Cash to Debt | 188% | below | Fitch FY2025 median |
| Debt | Debt to Capitalization | 28.9% | above | Fitch FY2025 median |
| Debt | Debt Service Coverage | 2.0x | below | rule of thumb |
| Assets | Average Age of Plant | ~12 years | above | rule of thumb |
| Assets | CapEx to Depreciation | 1.0x (median 1.43x) | below | rule of thumb / Fitch FY2025 |

The medians cover *all* rated nonprofit hospitals. Fitch also publishes medians by rating category ("AA", "A", ...), which would be the fairer bar for big academic systems, but those are in paid reports.

> Simple note to myself using pokemon analogy: profitability = how much we get make with this operation (?power - quality and quantity of my pokemons to get more pokemons); liquity = how much i have now to survive and run the operation before going broke (HP); debt = am i able to pay off loans healthily and what proportion of loan i have now compared to what i have? (inventory? don't really have a good analogy of debt/loan here in pokemon); assets = how old are equipment/property and whether i'm getting new stuff, maintaining old stuff, or have too much old stuff (age of pokemon, age of fighting tools etc)

## Let's Look At Some Literature {#lit}
[The Importance of Financial Statements in Clinical Practice](https://pmc.ncbi.nlm.nih.gov/articles/PMC11219140/pdf/gox-12-e5861.pdf) (Chandawarkar et al., PRS Global Open 2024) is written for us clinicians, department chiefs and admins. I like their approach! Instead of starting with dry accounting definitions, they start from the clinic itself: list your divisions, what each one costs to run (faculty, staff, supplies, shared costs split by usage), what each one brings in, and voilà, you've built a P&L statement. Same idea for the balance sheet and cash flow statement. 



## Limitations {#limit}
- Five systems, all large centers, no small.
- All thresholds are moving parts each year, and it's median, not really a threshold
- Different organization may use different terminology and parsing the information entirely depend on LLM. Since this is purely an education experiment to look through financial statement of non-profit, this shouldn't really affect our underlying goal. But please do not take this as an advice.
- Some organization we weren't able to get data.


## Opportunities For Improvement {#opportunities}
- might be helpful to look yearly at these orgnization and how they fare
- maybe look at [Understanding Healthcare Financial Management by Louis Gapenski and George Pink](https://catalog.nlm.nih.gov/discovery/fulldisplay/alma9916492903406676/01NLM_INST:01NLM_INST)

## Lessons learnt {#lessons}
- learnt that nonprofits have net assets instead of equity, and a surplus instead of profit
- learnt nonprofits have EBIDA not EBITDA
- learnt the different lingos of financial statement in non-profit 


If you like this article:
- please feel free to send me a [comment or visit my other blogs](https://www.kenkoonwong.com/blog/)
- please feel free to follow me on [BlueSky](https://bsky.app/profile/kenkoonwong.bsky.social), [twitter](https://twitter.com/kenkoonwong/), [GitHub](https://github.com/kenkoonwong/) or [Mastodon](https://rstats.me/@kenkoonwong)
- if you would like collaborate please feel free to [contact me](https://www.kenkoonwong.com/contact/)
