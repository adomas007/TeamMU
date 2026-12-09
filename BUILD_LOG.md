**Broke? — Discover what you really own.**

Build a fully functional, mobile-first fintech web application called **Broke?**, exclusively focused on Exchange-Traded Funds (ETFs).

**1. Product vision**

Create an engaging, intuitive and interactive ETF discovery, portfolio analysis and evidence-based investment decision-making platform for Gen Z, university students, retail investors and student investment clubs.

Combine the personalised discovery experience of TikTok, the visual storytelling of Spotify Wrapped and the analytical capabilities of professional ETF research platforms.

The application addresses a real problem: young investors frequently make investment decisions based on social media hype, FOMO, overconfidence and group opinions rather than research, diversification and measurable evidence.

Broke? should help users move from emotional investment decisions to informed, evidence-based individual and group decisions.

The core product promise is:

**More ETFs do not necessarily mean more diversification.**

The application should answer six fundamental questions:

- What do I actually own through my ETFs?
- How much do my ETFs overlap?
- How diversified is my portfolio?
- What other ETFs match my selected criteria?
- How would adding another ETF change my portfolio?
- Is my investment decision supported by evidence or influenced by behavioural biases?

Do not build a generic investing platform, trading platform, stock analysis website or general financial education app. Specialise entirely in ETFs.

**2. Design and user experience**

Create a premium, visually distinctive fintech experience.

- Dark, minimalist interface.
- Electric purple, emerald green and blue accents.
- Beautiful interactive charts and visualisations.
- Large typography and clear financial statistics.
- Mobile-first, responsive design.
- Smooth transitions, swipe gestures and micro-interactions.
- Minimal text and intuitive visual storytelling.
- Avoid traditional corporate dashboards and spreadsheet-like interfaces.

Create six main navigation sections:

**Discover | Explore | X-Ray | Lab | Decision Room | My DNA**

**3. Discover — personalised ETF feed**

Create a vertically swipeable, TikTok-inspired educational feed dedicated exclusively to ETFs.

Personalise relevant cards according to the user's existing portfolio, interests and investment preferences.

Content examples:

- You own Nvidia through multiple different ETFs.
- Your largest ETFs might overlap more than you think.
- Owning thousands of companies does not automatically eliminate concentration risk.
- These two ETFs track the same index but have different fees.
- What is the difference between MSCI World and FTSE All-World?
- How much could a 0.3 percentage point difference in annual fees cost over 20 years?
- How much emerging market exposure do you actually have?
- Can you guess which of these ETFs is more diversified?
- Are you investing based on evidence or following the crowd?

Each card should include a compelling headline, a verified statistic or explicitly labelled demonstration example, an interactive visualisation and a short explanation.

Include prediction quizzes, ETF comparisons, portfolio discoveries and behavioural bias awareness.

Allow users to make predictions before revealing calculated answers. Explain when their assumptions differ from the evidence, helping them recognise potential overconfidence.

Provide meaningful insights within 10 seconds without manipulative engagement mechanics.

**4. Explore — ETF discovery engine**

Create an interactive ETF discovery experience.

Allow users to search and filter ETFs by:

- ETF name, ticker or ISIN.
- Index tracked.
- Asset class.
- Sector.
- Geographic region.
- Expense ratio.
- Fund size.
- Number of holdings.
- Accumulating or distributing structure.
- Physical or synthetic replication.
- UCITS status.
- Currency and currency hedging.

Prioritise European UCITS ETFs.

Create thematic discovery collections including global diversification, emerging markets, artificial intelligence, cybersecurity, defence, healthcare, clean energy, dividend investing, small-cap companies and bonds.

Allow users to save ETFs to a watchlist, compare them and add them to a hypothetical portfolio.

**ETF Match**

Create an interactive questionnaire asking users about geographic interests, preferred sectors, investment horizon, desired diversification, fee preferences and asset class preferences.

Display ETFs matching the selected criteria and explain exactly why each ETF matches.

Do not present results as personalised investment recommendations or guarantee suitability or future returns.

**ETF Battle**

Allow users to select two ETFs and compare:

- Total expense ratio.
- Number of holdings.
- Underlying companies.
- Weighted holdings overlap.
- Geographic and sector exposure.
- Fund size.
- Historical performance over comparable periods, when verified data is available.
- Historical volatility, when verified data is available.
- Dividend policy.
- Replication method.

Use interactive side-by-side charts.

Include a "Guess the Difference" mode before revealing the results.

Highlight meaningful differences rather than declaring a universal winner.

**5. X-Ray — core ETF overlap analyser**

Allow users to create a portfolio by selecting ETFs and entering investment amounts.

Calculate and visualise:

- Total portfolio value.
- Number of ETFs.
- Actual exposure to underlying companies.
- Sector concentration.
- Geographic concentration.
- Weighted average ETF expense ratio.
- Pairwise weighted ETF overlap.
- Top 10 underlying holdings.
- Effective number of holdings.
- Portfolio concentration using the Herfindahl-Hirschman Index.

Calculate weighted ETF overlap using:

Overlap(A,B) = Sum of min(weight of holding i in ETF A, weight of holding i in ETF B).

Calculate actual company exposure using:

Company exposure = Sum of each ETF's portfolio weight multiplied by the company's weight within that ETF.

Calculate the Herfindahl-Hirschman Index as the sum of squared underlying holding weights, expressed as decimals.

For complete and consistently classified holdings data, calculate the effective number of holdings as 1 divided by the HHI.

Create a clickable overlap heatmap and, if feasible, an interactive network graph connecting ETFs through shared underlying holdings.

Allow users to click any company and discover:

- Which ETFs contain it.
- Its weight in each ETF.
- Its combined weight in their portfolio.
- The amount of indirect investment in that company.

Clearly distinguish equity, bond and other asset exposure.

Never treat incomplete holdings data as complete. Display the percentage of portfolio holdings covered by the available data. For incomplete data, clearly label calculated overlap as known overlap and do not claim exact total diversification or concentration.

**6. Lab — portfolio simulator and decisions under uncertainty**

Create an interactive ETF experimentation environment.

Allow users to:

- Add a new ETF to their hypothetical portfolio.
- Remove an existing ETF.
- Change ETF allocations.
- Compare alternative portfolios.
- Simulate geographic and sector shocks.
- Calculate long-term fund fee differences.
- Explore optimistic, neutral and pessimistic market scenarios.

Display before-and-after comparisons for overlap, concentration, geographic diversification, sector exposure and fund expenses.

Create a Portfolio Impact Preview showing how a selected ETF would change an existing portfolio before a user makes an investment decision.

Include editable hypothetical scenarios such as:

- Technology sector declines by 25%.
- US equities decline by 20%.
- Emerging market equities increase by 15%.
- Global equities experience a broad market downturn.

Calculate illustrative portfolio impacts using the relevant underlying exposures. Explain assumptions and avoid double-counting overlapping shocks.

Clearly distinguish measurable historical risk from uncertainty about future outcomes. Do not assign unsupported probabilities to scenarios or present simulated returns as forecasts.

Include a short educational explanation of decisions under risk and uncertainty.

**Fee Detective**

Allow users to adjust:

- Initial investment.
- Monthly contributions.
- Investment horizon.
- Assumed annual gross return.
- Annual expense ratio.

Compare the hypothetical long-term impact of different ETF management fees.

Display estimated final portfolio values, cumulative fund fees and the difference in final investment value under consistent assumptions.

Distinguish fund management fees from brokerage fees, transaction costs, spreads and taxes.

**7. Decision Room — evidence-based group investment decisions**

This is a core feature of the application, not an optional informational page.

Create an interactive decision-making environment for student investment clubs and groups of young investors.

For the MVP, allow multiple participants to record their decisions sequentially on the same device without registration or a database. Keep previous participants' responses hidden until everyone has submitted their independent assessment.

**Step 1 — Define the investment hypothesis**

Allow the group to select an ETF and formulate a testable investment hypothesis.

Examples:

- Adding this ETF will improve our portfolio diversification.
- This ETF provides geographic exposure that our portfolio currently lacks.
- This ETF offers similar exposure at a lower annual cost.

Allow the group to define measurable success criteria before reviewing the results.

**Step 2 — Independent predictions**

Ask every participant to independently estimate:

- Expected ETF overlap.
- Expected improvement in diversification.
- Expected concentration risk.
- Confidence in their assessment.
- Initial investment decision.

Hide other participants' responses.

This directly addresses herding behaviour, groupthink and overconfidence.

**Step 3 — Evidence review**

Automatically display relevant evidence from the application's ETF comparison, X-Ray and Portfolio Impact Preview features.

Compare participants' predictions with calculated results.

Highlight differences between assumptions and measurable evidence.

Require each participant to identify at least one argument supporting the investment and one argument opposing it.

This directly addresses confirmation bias and encourages critical thinking.

**Step 4 — Behavioural bias check**

Create a short interactive questionnaire asking:

- Are you interested in this ETF because it is currently popular on social media?
- Have you considered evidence against your original opinion?
- Are you expecting high returns mainly because of recent performance?
- Would you change your decision if other group members disagreed?
- Does this ETF genuinely improve diversification, or does it duplicate existing exposure?

Provide educational feedback about potential behavioural biases:

- Overconfidence.
- Herding.
- Confirmation bias.
- Fear of missing out.
- Groupthink.

Do not claim to scientifically diagnose biases. Present the feedback as a decision-making reflection tool.

**Step 5 — Risk and uncertainty**

Allow participants to examine hypothetical negative market scenarios before making their final decision.

Display how the proposed ETF would affect portfolio exposure and potential losses.

Require participants to acknowledge at least one material investment risk or uncertainty.

**Step 6 — Independent final vote**

Allow every participant to independently select:

- Include in the hypothetical portfolio.
- Reject.
- More research required.

Keep individual votes hidden until all participants have submitted.

Allow users to change their original decision after reviewing evidence.

**Step 7 — Group decision summary**

Display:

- Original and final voting results.
- Number of participants who changed their opinion after reviewing evidence.
- Arguments supporting and opposing the investment.
- Measured ETF overlap and portfolio concentration.
- Identified investment risks.
- Whether the initial investment hypothesis was supported by available evidence.
- Alternative opinions and disagreements.
- Questions requiring further research.

Do not automatically treat the majority opinion as the correct decision.

Allow the group to export or copy its decision summary.

The entire Decision Room should demonstrate how independent thinking, measurable evidence, consideration of opposing arguments and risk analysis can improve group investment decisions.

**8. My DNA — ETF investment identity**

Create a personalised portfolio fingerprint inspired by Spotify Wrapped.

Generate a Portfolio DNA visualisation based on:

- Underlying company exposure.
- Sector exposure.
- Geographic exposure.
- ETF overlap.
- Asset class allocation.
- Portfolio concentration.

Assign descriptive portfolio archetypes using transparent rules.

Examples:

- The Global Explorer.
- The Tech Enthusiast.
- The Index Purist.
- The Sector Specialist.
- The Dividend Seeker.
- The Emerging Markets Explorer.

Create visually appealing shareable cards with personalised ETF statistics.

Hide exact portfolio values by default.

Include educational explanations of the portfolio's characteristics without presenting an archetype as inherently good or bad.

Prioritise the current portfolio fingerprint. Monthly and annual Wrapped reports are optional and should only be implemented when sufficient historical snapshots exist.

**9. Management theory integration**

The application must visibly demonstrate the following course concepts through functional user interactions.

**Decisions under risk and uncertainty:** Users evaluate hypothetical market shocks, compare alternative portfolios and recognise uncertain future outcomes in Lab and Decision Room.

**Overconfidence:** Users estimate ETF overlap and diversification before revealing actual calculated results. They compare confidence with evidence.

**Herding:** Participants submit independent opinions before seeing other participants' decisions.

**Confirmation bias:** Participants must consider supporting and opposing evidence before reaching a decision.

**Group decisions and groupthink:** Independent voting, alternative opinions and recorded disagreements prevent immediate conformity to the majority.

**Hypotheses and evidence:** Users formulate investment hypotheses, define measurable criteria and test their assumptions using portfolio analysis.

Display brief contextual explanations of these concepts during the relevant interactions.

Create an accessible "Science Behind Broke?" page explaining how each management concept is implemented and where users can experience it.

The theory must be embedded in the working features, not merely described on this page.

**10. Research evidence and user testing**

Include a section explaining the real problem Broke? addresses.

Provide space for the development team to add verified research statistics, source links, publication years and an anonymised interview quote from a young investor.

Do not invent research statistics, academic references, interviews or testimonials.

Create a functional user-testing feedback feature asking users:

- Was the ETF overlap analysis understandable?
- Did the application reveal anything unexpected about your portfolio?
- Did the evidence influence your original investment decision?
- How easy was the application to use?
- What should be improved?

Store feedback locally and allow the development team to view or export it.

**11. Data and technical requirements**

Use React, TypeScript, Tailwind CSS and interactive charting libraries.

Start with approximately 10–15 popular European UCITS ETFs across providers such as Vanguard, iShares, SPDR, Xtrackers and Amundi.

Use verified holdings data from official fund providers where accessible and permitted.

For every ETF, display:

- Data source.
- Holdings date.
- ISIN.
- Data completeness.
- Last update.
- Whether the data is verified or demonstrative.

If verified data is unavailable, use explicitly labelled demonstration data. Do not fabricate current ETF statistics, historical returns or official holdings.

Demonstration datasets must contain internally consistent holding weights and security identifiers so that the overlap analyser produces mathematically accurate results.

Support CSV imports of ETF holdings if feasible.

Normalise underlying security identifiers and distinguish share classes, issuers, duplicate listings and fund structures. Use security-level identifiers for overlap calculations and group verified issuer exposures separately where appropriate.

Validate financial formulas and test overlap, allocation, concentration and fee calculations.

Handle invalid inputs, zero investment amounts, missing data and empty portfolios safely.

Store portfolios, watchlists, group decisions and progress in browser local storage.

Include a clearly labelled example portfolio and a reset option.

Do not require registration, paid services, API keys or a database for the MVP.

All navigation elements, buttons, filters, calculators and visualisations must work.

Ensure the application can be publicly accessed on desktop and mobile devices without logging in.

Do not collect sensitive financial or personal information.

**12. MVP development priorities**

Build the following features first, in this order:

1. ETF search, exploration and comparison.
2. Portfolio creation.
3. Accurate X-Ray overlap analyser.
4. Portfolio Impact Preview and market scenarios.
5. Decision Room with independent voting, bias checks, investment hypotheses and evidence review.
6. Personalised Discover feed.
7. Fee Detective.
8. Portfolio DNA.

Advanced animations, network graphs, additional filters, ETF matching, CSV imports and historical Wrapped reports are secondary.

If a feature cannot be implemented reliably, simplify it rather than creating a non-functional button or misleading visualisation.

**13. Final product requirements**

The application is being developed during a four-hour university hackathon for:

**F3 — Investing because TikTok said so.**

The assessment evaluates five equally important criteria:

- A functional application.
- A real problem supported by evidence.
- Management theory visibly implemented inside the application.
- An effective solution to the identified problem.
- A clear demonstration and development build log.

Make the application easy to demonstrate within a two-to-three-minute video.

Provide a compelling user journey: discover an ETF, create a portfolio, reveal hidden overlap, test an investment hypothesis and make an evidence-based group decision.

Create a README documenting the application's purpose, functionality, management theory, data limitations, financial formulas and technical implementation.

Ensure the project can be published through a public link and its source code saved to a public GitHub repository.

The application is an educational research and decision-support tool, not a financial adviser or trading service.

The final product must feel like a specialised, innovative ETF research and discovery platform that actively helps young people replace investment hype with evidence.

**Discover what you really own. Question what you believe. Decide with evidence.**

Build the first functional version now, prioritising the core features over unnecessary complexity.
