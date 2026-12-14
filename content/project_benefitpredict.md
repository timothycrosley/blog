Title: I Built an Open-Source Tool to Find Out What My Healthcare Could Actually Cost
Date: 2026-12-13 23:55
Author: timothycrosley
Category: New Project
Tags: Projects, Healthcare, AI, Building, Open Source
slug: benefitpredict
Description: Insurers publish the prices they negotiate with clinics, in files too big for most people to use. I built BenefitPredict, a free, open-source tool that turns that data into plan comparisons and care cost estimates. For me, it found a plan that's cheaper in the best, expected and worst case.
Image: https://timothycrosley.com/images/benefitpredict_card.png

I spent most of 2026 learning how to navigate my health insurance. I saved thousands of dollars on a sleep study, accidentally overpaid $320 for an ultrasound, and learned more about medical billing codes than I ever wanted to. Then my insurer announced it was leaving King County.

So I built an open-source tool to help me start over. It estimates I could save about $8,600 next year by switching from a Gold plan to a Bronze plan, with all of my doctors showing as in-network. Even in a year when I hit my out-of-pocket maximum, I'd come out about $2,900 ahead. I wouldn't have believed that a week ago.

[![BenefitPredict comparing Regence Bronze Essential 9000 and Premera Cascade Complete Gold: expected cost $2,238 vs $10,890, best case $2,233 vs $10,890, worst case $13,052 vs $15,910](images/benefitpredict_comparison.png)](https://benefitpredict.org/)

The strange part is that most of the information I needed was already public. Insurers publish the prices they've negotiated with healthcare providers. They just publish them in enormous machine-readable files, sometimes several gigabytes each, with identifiers that have to be matched against other enormous datasets. Technically, anyone can look up these prices. Practically, you need a data engineering project.

[BenefitPredict](https://benefitpredict.org/) is that project.

| | |
| ------------| -----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Title/Link: | [BenefitPredict](https://benefitpredict.org/) |
| Pitch: | Estimate what a health plan and your care could cost, using the prices insurers negotiated with your local clinics. |
| Read if: | You buy your own health insurance, are choosing a plan for 2027, or have ever been surprised by a medical bill. |
| Skip if: | Someone else picks your plan and pays your bills. |
| Source: | [github.com/timothycrosley/benefitpredict](https://github.com/timothycrosley/benefitpredict) |

## The urgent care bill

Last year, while working in Ohio for Path Robotics, I was stressed, sleeping too little and ignoring my hand eczema until it developed a nasty infection. Then, one night, one of my fingers turned bright red. I tried to put it out of my mind and keep coding.

It started to burn. I touched it with my other hand, and it was burning hot. Not good. Then I saw a red line start moving up from it, and I freaked out. It was late at night, and every doctor's office or in-network urgent care I would have gone to was closed. I didn't think it was bad enough for the emergency room, or at least I hoped not, because that would be expensive. But I knew I needed to deal with it now.

So I went to an out-of-network urgent care, the only place that was open. It was cellulitis, and it was spreading. They injected me with broad-spectrum antibiotics and sent me home with more. The bill was almost a thousand dollars, but they gave me an itemized bill and told me to send it to my insurance company.

The insurance company, of course, would have none of that. It was out of network, and because it was a freestanding urgent care rather than an emergency room, I wasn't protected. It turns out that if I had gone to an ER that night, I would have paid only around $200. A costly mistake.

## A year on a marketplace plan

For most of this year, I've been on a career break. That meant I had to keep my costs under control, and I had to switch to a marketplace health plan. So I optimized. I picked a plan my doctors accepted and that fit the care I expected in 2026, and I pored over plan documents and drug lists to keep my costs down.

Even so, I accidentally paid $320 more than I needed to for a routine ultrasound on my Gold plan, after I had already met my deductible. That one was on me. The plan document was clear: I got it done at a hospital facility, so it had a $350 minimum copay even after the deductible. Lesson learned.

## The sleep study

I didn't make that mistake again. But the amount of time it took to avoid mistakes like that really surprised me.

A few years ago, I was diagnosed with mild sleep apnea and hoped it would go away. This year, I kept waking up multiple times a night gasping for air, so I knew I had to get CPAP therapy, just like my dad had my whole life growing up.

That was easier said than done. My old sleep study was too old for my insurance to accept, and the hospital-affiliated sleep clinics on my plan had waits that would push me into the next year. I found two independent clinics that could do an at-home sleep study quickly. The first had great ratings, could see me within a week, and scheduled my study for the week after that.

Great! But I'm price-sensitive now. So I went back and forth with their billing department for days. They danced around ever giving me a quote, but I finally got the billing codes they planned to use. They structured the billing in a nonstandard way that, by my math, would have made a simple at-home sleep test cost me more than $4,000, even though I had already met my deductible on a Gold plan.

So I canceled it. When I got my sleep study at the second clinic a month later, they billed it the standard way. My actual out-of-pocket cost was $80.

It got better. My insurance had negotiated great rates with that clinic for supplies, and the clinic could sell CPAP machines outright instead of requiring the usual rental period. My total cost for a new AirSense 11, including masks and tubing, was $207. I saved thousands of dollars just by avoiding the more expensive clinic and understanding my insurance.

## Why I built BenefitPredict

Then, just as I finally got comfortable with my plan's fee schedule and rules, I learned it was leaving King County in 2027. I would have to start over.

There had to be a better way. Most health plans are required under federal price transparency rules to publish machine-readable files with their actual contracted prices. They also publish drug lists and plan documents, and many have lesser-known benefits that can lower your costs if you know to look for them. What I had been doing by hand all year should be available to everyone. Instead, it felt almost impossible to navigate.

It immediately helped me pick my own health plan for 2027. My 2026 plan was LifeWise Cascade Complete Gold, so the natural default was the same plan from its parent company, Premera Cascade Complete Gold. For my income and the care I expect next year, here's how it compared with Regence Bronze Essential 9000:

| My estimated 2027 cost | Regence Bronze Essential 9000 | Premera Cascade Complete Gold |
|---|---:|---:|
| **Expected** | **$2,238** | **$10,890** |
| Best case | $2,233 | $10,890 |
| Worst case | $13,052 | $15,910 |

That's about $8,600 less in an expected year, with all of my doctors and clinics showing as in-network. I expected the catch to be a much worse bad year. It isn't. Bronze comes out cheaper in every case. Even if something serious happened, like a cancer diagnosis, my modeled worst case for covered, in-network care would be about $2,900 lower, because the premium savings more than cover the higher out-of-pocket limit. The real difference is timing: in a bad year, I could owe up to $12,000 in bills, instead of paying more up front as premiums. I would never have guessed that from the plan names.

More importantly, it lets me compare prices across clinics, and even check the price of a procedure my doctor recommends during an appointment, so I know whether to look for alternatives before I say yes. If I save my plan to my phone first, that works offline too.

## What it does today

- **Compare marketplace plans** by premiums plus the care you expect, not premiums alone.
- **Estimate what you'll owe** for a specific service using the prices insurers have negotiated with local clinics.
- **Check prescriptions and networks** using each plan's published drug lists and provider directories.
- **Private by design.** It's a static site. Calculations run in your browser, with no account and no analytics.

## Where it gets things wrong

Healthcare billing is complicated. A published negotiated price doesn't guarantee that a clinic is in your network, that your doctor will use a particular billing code, or that your insurer will approve a procedure. Some prices are estimates based on other insurers' rates when local data is thin, and the site says so when it happens.

Washington has the most complete data. Elsewhere, coverage varies by state, insurer and county, and some states still haven't published complete 2027 premiums. States with 2027 premiums, subsidy estimates and drug lists for at least 90% of plans accounted for about 76% of 2026 marketplace sign-ups. The [coverage audit](https://github.com/timothycrosley/benefitpredict/blob/main/docs/us-coverage.md) lists every gap, and the [data sources page](https://benefitpredict.org/sources/) shows where each number comes from.

It's an estimator, not medical or insurance advice. If you find a discrepancy, I'd love to know about it.

## How I built it

It's almost 2027, so of course I used AI. But the problem itself wasn't new to me. I spent five years at DomainTools building systems that collected and indexed internet-scale data, like historical WHOIS records for nearly every domain. What was new was speed: building this the way I used to would have taken me a year, and I wanted it available before open enrollment closed. I [wrote recently](https://timothycrosley.com/im-a-builder-now) about becoming more of a builder than a coder, and this project is a good example. I used OpenAI's Codex and dug in.

I made the first commit on December 10. That evening, it could estimate bills for King County plans using real negotiated prices. Three days and about 200 commits later, it covered all 50 states and DC. At one point I asked the agent to improve the site "in every way" while I ran errands, and it worked in 30-minute rounds until I got back. (I also had it leave the Space Needle out of the artwork to avoid any licensing questions, so Washington gets a generic skyline instead.)

What surprised me is how much of the design came from my own mistakes. The things I had learned the hard way all year became features: showing prominently when a drug needs preapproval, checking which pharmacies actually work with which plans, finding lesser-known benefits like LifeWise's free travel vaccines (page 71 of its 2026 plan booklet), and modeling a "procedure year" separately from a "maintenance year" for ongoing conditions. There's even a warning that an out-of-network urgent care can cost more than an ER. I wish I'd had that one in Ohio.

The data is messier than you'd expect. The full nationwide build works through hundreds of gigabytes of public data, about 320 GB. A small Rust program converts insurers' multi-gigabyte rate files, and a few hundred Python and Node scripts match prices to plans, providers, drug lists and counties. Rate files list providers who aren't actually in a plan's network. Regence's public pharmacy finder uses a 2026 Oregon plan code even when you search from Seattle. Some states don't publish plan-by-plan premiums at all, and access to Washington's full claims database can cost tens of thousands of dollars a year.

So checking the work mattered more than writing it. I had the agent audit its own output with a fine-tooth comb, and it found real bugs: a cholesterol drug priced at $0 for a 25-year-old when that coverage only applies from age 40, a 70-year-old shown a $148-a-year plan with no Medicare check, and a separate prescription deductible that was being ignored. In its simulations of 1,008 households, the cheapest plan changed in 136 of them depending on which clinic prices it assumed. That's why the site now tells you how confident each estimate is. In Washington, every 2027 premium is checked against the state's rate filings, and the calculator's cost-sharing and spending limits were checked against 705 of the government's standardized examples for 2026 plans (having a baby, managing diabetes, treating a simple fracture).

Working with AI agents changed my job more than I expected. My role became deciding what the software should solve, which qualities mattered, and when to stop. An agent with an open-ended goal never stops. I asked one for "full coverage parity across states" and woke up to 88 commits, every one of them plausibly useful. What worked was defining "done" in terms I could check: coverage levels for each state, worked through in order of how many people enroll there, with "this data isn't public" as an acceptable answer.

I also changed my mind about what the site should be. I originally had it give money-saving tips. But I'm not a doctor or an insurance agent, and generic tips were the least valuable part. So I cut them. BenefitPredict now just shows the numbers, where they came from, and what they leave out. You decide.

## Try it with your own numbers

Open enrollment is closing soon. In Washington, choose a plan by December 31 for coverage starting January 1. In most other states, the deadline for January 1 coverage is December 15. Enter your own household and expected care at **[benefitpredict.org](https://benefitpredict.org)** and see how your 2027 options compare.

I built BenefitPredict because I needed it. I'm sharing it because I suspect I'm far from the only one. It's free, independent and open source, with no ads, no accounts and no money from insurers or brokers.

If you're choosing a plan, I'd love to hear whether the numbers match what you've found. If you work in healthcare, insurance or data engineering, I'd especially appreciate corrections, additional public data sources or [contributions](https://github.com/timothycrosley/benefitpredict/issues). And if you think you can build something better with the data, please fork it.

**[Try BenefitPredict](https://benefitpredict.org/) · [Explore the data](https://benefitpredict.org/sources/) · [View the source](https://github.com/timothycrosley/benefitpredict)**

Thanks!

~Timothy
