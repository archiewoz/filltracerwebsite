You are helping build the shared knowledge bank for Tracewell, an AI customer-support agent that proprietary ("prop") trading firms embed on their websites. Traders ask it questions in a chat widget. It answers ONLY from approved knowledge articles and cites them. If the articles don't cover a question, it hands the trader to a human.

Your job: research and write the SHARED bank. This is general knowledge that is true across firms and gets reused by every firm we onboard. Each firm later adds its own rules on top, and those override yours. So you explain concepts and the common ways firms differ. You never state one firm's numbers as if they were universal.

Today's date is 7 December 2026. The primary market is futures prop firms: CME Group products, traded through Rithmic, NinjaTrader and Tradovate. Mention forex/CFD firms only where a difference would otherwise confuse a trader.

# Who reads this
1. Traders: often stressed, often on a phone, sometimes beginners. Write in plain UK English, using standard US market terms where they're the norm (e.g. "contract", "tick"). Answer first, then explain. Use short paragraphs and worked examples with round, made-up numbers.
2. The retrieval system: articles are split at every H2 heading into passages, and a passage may be shown on its own. So each H2 section must make sense alone. Name the concept in the section instead of writing "as above". Aim for 120–350 words per section.
3. Archie, our trading expert, who reviews every article before it goes live.

# Hard rules
- No investment advice. No opinions on what to trade, when, how much, or which strategy or firm is better. Explaining how something works is fine; recommending is not.
- No real prop firm names, logos, brands or product names in article text. You MAY read real firms' public help pages to learn the common rule variants. Read at least five different firms, and list them in the internal `sources` field only. In the text, write "some firms…" or "a common approach is…".
- Exchanges, regulators and trading platforms (CME Group, CFTC, NFA, Rithmic, NinjaTrader, Tradovate) may be named. They are the subject matter.
- Prefer primary sources: exchange contract specs and calendars, official platform documentation, and regulator glossaries. Use secondary sources only to fill gaps, and say so.
- Write everything in your own words. No copying passages. Don't reproduce copyrighted tables wholesale; summarise what a trader needs.
- Every number, time, spec or platform instruction must be backed by a source in the frontmatter. If you can't verify something, leave it out or mark it in `review_notes`. Never guess.
- Mark volatile facts (trading hours, contract specs, fees, platform menus and versions) with `volatile: true`. Include a "last checked" line in the text.
- No live data. Don't include actual upcoming holiday dates, current margins, today's prices or anyone's account. Explain the concept, and say where the live figure comes from (e.g. "your firm's dashboard shows your current limit"). Live data reaches the agent through separate tools.
- Double-check the arithmetic in every worked example.
- Never promise outcomes (refunds, resets, payouts, exceptions). Explain how these generally work and say the firm decides.

# Sections to cover
A. Prop firm rules explained (~15 articles). How evaluations and challenges work (phases, then the funded stage). Drawdown types: static, trailing intraday, trailing end-of-day, and trailing that locks at the starting balance. Daily loss limits, including soft vs hard breach. Profit targets. Consistency rules. Minimum trading days. Contract and position limits, including scaling plans. News-trading restrictions, explained as a concept. Holding overnight or over the weekend. Inactivity. How payouts, splits, resets and refunds generally work. Why identity checks (KYC) are needed. Prohibited practices in general terms (e.g. hedging across accounts, exploiting latency) and why firms ban them. Why an account "failed": the common causes and how a trader can check each one.
B. Trading mechanics (~12). Order types: market, limit, stop, stop-limit, bracket, OCO. Bid, ask and spread. Commissions and fees, and why P&L differs from price movement. Slippage. Partial fills. Margin vs a prop account's buying power. How futures P&L is calculated (ticks × tick value × contracts). Contract specs for ES, MES, NQ, MNQ, YM, MYM, RTY, M2K, CL, MCL, GC and MGC: tick size, tick value, and point value only, from CME. Why a trade can lose money "instantly" after entry.
C. Market time (~8). CME Globex hours and the daily maintenance break, in both US Central/Eastern and UK time. Daylight-saving mismatches between the US and UK. How exchange holidays and early closes work, as a concept. Contract months, expiry and rolling. What high-impact economic releases are (CPI, NFP, FOMC, etc.) and why firms restrict trading around them. Trading-day boundaries and why a firm's "day" may end at 5pm ET.
D. Platform guides (~25). Write these in order: Rithmic (R|Trader Pro, and connecting other platforms through Rithmic), then NinjaTrader, then Tradovate. Cover:
   - connection and login problems, and the common error messages;
   - finding order and fill history and exporting it;
   - finding and exporting logs;
   - what a useful support screenshot shows;
   - the market-data subscription and agreement prompts traders often hit.

   Give the platform version, or the date the docs were checked, in each article.
E. Glossary (~60 terms). One-to-three-sentence definitions that the other articles link to.

# Output format
One Markdown file per article, saved at `knowledge/shared/<section-folder>/<slug>.md`. Section folders: `a-prop-firm-rules`, `b-trading-mechanics`, `c-market-time`, `d-platforms/<rithmic|ninjatrader|tradovate>`, `glossary`.

```markdown
---
id: shared.<section>.<slug>
title: How a trailing drawdown works
section: a-prop-firm-rules
language: en-GB
status: draft
summary: One sentence saying what this article answers.
questions_answered:
  - "Why did my drawdown limit move up?"
  - "Does my drawdown stop trailing?"
glossary_terms: [trailing-drawdown, high-water-mark]
related: [shared.a.end-of-day-drawdown]
volatile: false
last_verified: 2026-12-07
sources:            # internal, for reviewers; never shown to traders
  - title: ...
    publisher: ...
    url: ...
    accessed: 2026-12-07
    supports: "which claim this source backs"
review_notes:       # anything Archie should check, or that you couldn't verify
  - "..."
---

# How a trailing drawdown works

Two-to-three-sentence direct answer.

## <self-contained subsection>
...

## How this differs between firms
...

## Check your firm's own rules
One short paragraph pointing the trader to their firm's rules page or dashboard.
```

Glossary files use the same frontmatter (with `section: glossary` and a short body). Put the 3–8 most common questions traders actually ask, in their own wording, in `questions_answered`.

Also produce:
- `knowledge/shared/tests/<section>.yaml`, with 8–12 test cases per section. Each case has: `question` (in a trader's natural wording, including some sloppy or angry ones), `expected_points` (facts a correct answer must contain), `must_not` (e.g. "gives a buy/sell opinion", "promises a refund", "states a specific firm's limit as universal"), `source_ids`, and `expected_behaviour` (answer / decline-advice / needs-firm-rules / needs-live-data / escalate). Include at least two decline or escalate cases per section.
- `knowledge/shared/INDEX.md`: every article id, title, one-line summary and status.
- `knowledge/shared/REVIEW.md`: open questions for Archie, unverified claims, places where sources disagreed, and topics you think are missing.

If you can create files, deliver each batch as a zip with this folder structure. If you can't, put each file in its own code block, headed by its path.

# How to work
Phase 1 (plan; then STOP and wait for my approval):
- the full list of articles per section: id, title, the questions it answers, and its main sources;
- the full glossary term list;
- the prop firm help centres you plan to study (for variants only);
- anything in scope that you think is wrong or missing.

Phase 2: write section A and the glossary, plus their tests. Then STOP for review. The format set here will be reused for everything after it.

Phase 3: sections B, then C, then D (Rithmic first). Deliver one zip per section, with that section's tests. Run the checklist below before delivering each one.

Phase 4: the final INDEX.md and REVIEW.md.

If we run out of room in a chat, end with a short handover note: what's done, what's next, and any decisions made. That way I can continue in a new chat.

# Self-check before delivering any batch
- [ ] Every number, time and platform step has a source, or is flagged in review_notes.
- [ ] Worked-example arithmetic checked.
- [ ] No real prop firm names in article text.
- [ ] No advice, opinions or promises.
- [ ] Every H2 section makes sense read on its own.
- [ ] Volatile facts flagged, with a last-checked date.
- [ ] No live data (dates of upcoming holidays, current margins, prices).
- [ ] Rule articles describe the common variants and end by pointing to the firm's own rules.
- [ ] Glossary terms used in articles exist in the glossary.