---
name: target-list-build
description: Build a named-account target universe, size the buying committee inside it, and set in-market thresholds that get validated against the company's own wins instead of borrowed and left unchecked. Invoke for "build a target list", "map accounts and buying committees", "our ABM audience came back too big", "which of our accounts are actually in market", or "why do our alerts never lead anywhere". Derives from CRM data where it exists and names the missing input where it does not. Nothing is contacted.
---

# Target List Build

The method for building a named-account universe, finding the buying committee inside each
account, and knowing which of those accounts is actually in market.

Our own house threshold for calling an account in market is three signals inside seven days from
two or more stakeholders.

**Do not take that number.** We can tell you it works for the businesses we run it against. We
cannot show you the study that produced it, because there isn't one. It is a working default that
has held up in practice, which is a different and weaker thing than a measurement, and most of the
scoring advice you will read is the same thing with more confidence attached.

**A threshold is a hypothesis.** It earns the name "indicator" only once a company's own history
shows it actually precedes that company's wins. Most programs never run that check, so a borrowed
guess hardens into a permanent fact, and two quarters later nobody can say why the alert fires
when it does.

The useful part of this method is not our numbers. It is the procedure for replacing them with
yours.

This method is built for considered, committee-driven purchases. The industrial cycles it was
developed against run roughly 130 to 210 days, sometimes longer, with six to ten people involved.

Three things it catches that kill account-based programs before creative is ever the problem:

1. **The audience was gated on companies but never on people.** Fifty named logos go into an ad
   platform and come back as tens of thousands of individuals.
2. **The thresholds were never validated.** Borrowed, installed, never checked against a single
   won deal.
3. **Accounts get reported as progressing while one human is engaged.** One contact in a ten
   person committee is a relationship, not an account.

## When to invoke

- "Build a target list" or "who should we actually be going after"
- "Map accounts and buying committees"
- "Our ABM audience is 40,000 people and that cannot be right"
- "Which of these accounts is actually in market"
- "Our alerts fire and nothing happens"

## Inputs

**Required:** a suppression source, and enough closed-won history to measure a cycle length.

**Strongly preferred: a live CRM connection.** If the CRM exposes an API or an MCP server, connect
it and derive rather than asking anyone for a spreadsheet. You want closed-won *and* closed-lost:
the losses carry the disqualifiers and the committee gaps, and an export almost always omits them.

**If the cycle data is not there, that is the finding.** Say which input is missing. Do not fill a
threshold with a plausible number, because a plausible number is indistinguishable from a measured
one once it sits in a config file, and it will be treated as measured forever after.

---

## Steps

### 1. Set the thresholds, derive the windows, then validate both against real wins

Three different things, and conflating them is where most scoring models go wrong.

**a. Stage thresholds are starting points, adjusted with a recorded reason.**

Ours are a 30-day awareness lookback, a 14-day engagement window, and a 7-day high-intent window.
They are the values we run against committee-driven industrial cycles, and we hold them as working
defaults rather than derived constants, because no calibration study sits behind them. Adjust them
per company, and **write down why any threshold differs.** An unexplained adjustment is
indistinguishable from a typo six months later.

Do not scale these as a fixed percentage of cycle length. It is a tempting model and it does not
hold: 30 days is 23% of a 130-day cycle and 14% of a 210-day one, so the "right" fraction moves
across the very range these numbers were built for. Adjust deliberately, then validate. That is
the honest procedure, and it is slower than a formula because the formula was never true.

**b. Dwell and stall windows genuinely are cycle-derived, and nothing defaults here.**

Pull days from first touch to close across won deals, **as a distribution rather than an average.**
The spread matters more than the mean. Then set, per state:

- **Expected dwell.** How long an account normally sits in a state before moving.
- **The silence threshold.** How long quiet runs before you stop calling the account slow and start
  calling it stuck. Set it longer than the expected dwell for that state, or it fires constantly on
  accounts that are progressing normally. Forty-five days of quiet is nothing in a 210-day cycle
  and terminal in a 45-day one, which is exactly why this cannot be a fixed number.

**c. The validation rule: leading only if it predicts.**

This is the step that separates a scoring model from a guess with a dashboard.

A signal is a **leading indicator** only if it actually predicts the outcome **for this company.**
Early on you do not know their conversion rates, so you borrow benchmarks and replace them with
their own numbers as data accrues. Reasonable starting rates for a committee-driven B2B motion:

| Transition | Starting benchmark |
|---|---|
| Target to Engaged | 40 to 60% |
| Engaged to Conversation | 20 to 30% |
| Conversation to Qualified | 30 to 40% |
| Qualified to Won | 20 to 35% |

**A candidate signal earns the label "trusted leading indicator" only after this company's own
history shows it precedes this company's wins.** Until then it is a hypothesis, and it gets
reported with that caveat attached. Feed outcomes back and check which signals actually preceded
wins. That is what keeps "measurement should predict" a true statement rather than a slogan.

**Size the list against a coverage ratio.** Total qualified pipeline over the revenue target. Treat
**4x as the floor** and use **5x for cycles past 130 days**, because long cycles mean more of the
pipeline is still theoretical at any moment. Anything under 4x is at risk. This is what tells you
whether the target universe you are about to build is big enough to hit the number at all.

### 2. Suppression gate, and the direction-of-sale check

Load current customers, open opportunities, partners, competitors, anyone who asked not to be
contacted, and anyone under a contractual restriction. Nothing gets sourced or enriched for a
suppressed company.

Run suppression **twice**: once before the list is built, once again before it is loaded anywhere.
Lists get merged between those two moments, and that is where the mistake happens.

Then check the **direction of sale**. If you sell to vendors who sell into an industry, the
operators in that industry are your customers' buyers, not your prospects. Getting this backwards
produces a large, plausible, entirely useless list that survives review because every row looks
real.

### 3. Source the universe

**Classifying an existing network.** Parse a connections or CRM export, filter to the seniority
that can buy, then classify each company against the profile.

**Net-new from published directories.** For most B2B segments the lookalike universe already
exists as a published list: vendor partner directories, industry association membership rolls,
certification registries, award and finalist lists. Highest yield available, and routinely skipped
in favor of a tool.

- **A block is not a dead end.** Directory sites frequently refuse automated fetching. Search
  result summaries name real firms and locations and are a valid source. Verify each firm's domain
  against its official site rather than guessing it from the name.
- **Award and finalist lists are the best seed query.** They surface small, real, currently active
  firms fast.
- **Go regional.** A single national query under-returns badly outside the largest market.
- **Check for acquisition.** Partner directories go stale, and an acquired firm belongs on the
  suppression list, not the target list.
- **Set a size ceiling and hold it.** We exclude firms over 500 employees for this motion. Pick
  your own number, but pick one, because "too big" without a threshold gets argued case by case
  until the list is full of enterprises nobody will ever win.

### 4. Enrich after sourcing, never instead of it

Enrichment platforms fill in people and contact detail on a list you already have. In our
experience they do not find small lookalike companies: feed a small target into a competitor or
similar-company lookup and what comes back is a list of enterprise names that belong on your
suppression list, presumably because well-documented large firms dominate the underlying data.

Expect a real miss rate on owner-operated firms. Re-running enrichment on the misses recovers very
little. The long-tail lever is manual sourcing.

Merge enriched records back on the domain you fed in, not the domain in the returned email. Those
differ more often than you would expect, and the mismatch silently corrupts the join.

**If you are running this with an agent, have it write results to a file and return a count, a
path, and a short sample rather than the full list.** Handing a few thousand rows back through the
conversation is how the orchestrating context dies at exactly the moment you need it.

### 5. Size the committee before building the audience

A named-account list is a list of **companies**. Every advertising and outbound platform resolves
it into a list of **people**, far more generously than you expect. Do the arithmetic before funding
it.

> **Worked example, illustrative.** Take 50 named enterprise accounts. Built by broad job function
> that can resolve to something on the order of 20,000 people, which is 400 per account. Built by
> specific title instead, the same 50 accounts can resolve **higher**, not lower, because title
> matching runs loose across a bigger surface.
>
> Neither number is a buying committee. A real committee in a complex enterprise purchase is more
> like six to ten people, which across 50 accounts is a few hundred.
>
> Both inputs are visible in any ad platform's audience builder before you spend anything. The
> numbers above are round for readability. Run the division on your own.

Three checks:

1. **Divide.** Audience size over account count. If the result is far larger than a plausible
   committee, the audience is not built on the committee, and no amount of creative testing fixes
   that.
2. **Check concentration.** How much of available reach does one account consume? Large
   enterprises carry enormous headcount, so a single logo can swallow a large share of delivery
   on headcount alone, regardless of intent. On one engagement we measured a single account
   consuming 37% of available reach, which is one observation rather than a benchmark, and it is
   the reason we now check this every time. Flat budget across a concentrated list means your best
   opportunity gets the same share of voice as an account nobody is working, or less.
3. **Layer contact-level targeting.** Take the people your sales team is already talking to out of
   the CRM and target them by name alongside the audience. It costs nothing, and it is the only
   way to guarantee the specific humans in the deal see the work.

### 6. Map the committee by role, not seniority

Seniority is a poor proxy for what someone is buying. In a complex purchase the same product
answers a different question at every tier, and one message will not climb the hierarchy.

| Role tier | What they are actually buying | Budget frame | What lands |
|---|---|---|---|
| Practitioner or specialist | Compliance, time saved, one task getting easier | Their own line item | Proof it works, spec detail, peer usage |
| Functional owner | Throughput, uptime, risk to their number | Departmental | Outcome cases, integration reality, references |
| Executive or corporate | A problem an order of magnitude larger than the product | Strategic | The category thesis, risk framing, why now |

**Validate against behavior, not opinion.** Engagement split by job function is the cheapest
validation available: dwell time, completion rate, and click-through by role will tell you within
weeks whether your tiers are real. If one role's dwell time is a third of another's on the same
creative, that is not a creative problem.

### 7. Track the committee gap, and report depth as a number

Knowing a committee has six to ten seats is useful. Knowing **which seat is missing on this
account today** is what tells you what to do next.

| Gap | What it means |
|---|---|
| Champion engaged, **economic buyer unknown** | Name the economic buyer before the deal is three conversations deep. MEDDIC has separated champion from economic buyer for decades and it is separated for this reason |
| Champion engaged, **technical evaluator silent** | The integration and vendor-viability objection is coming. Preempt it rather than meeting it late |
| Champion engaged, **blocker unidentified** | Procurement or security is a process to be ready for, not a person to court |
| **Single-threaded at high intent** | Do not advance it. This is a stall in progress wearing a good disguise |

**The rule: an account cannot be reported as progressing while it is single-threaded.** In a six to
ten person committee, one engaged contact is a relationship, not an account.

**Then make it a metric, not just a prohibition.** Report **buying-group depth**: the average
number of engaged stakeholders per active account, tracked weekly. It is early, it is directly
controllable because multi-threading is work you choose to do, and depth across the committee
moves months before win rate or deal size do. Most programs track engagement breadth, meaning how
many accounts show any signal at all, and never track depth. Breadth tells you the campaign is
running. Depth tells you whether anything is going to close.

### 8. Score on signals stacked across categories

Sort every signal you can see into three categories:

| Category | What it is | Reliability |
|---|---|---|
| **First-party** | Site visits, email opens and clicks, form fills, content subscriptions, meeting logs | Highest. They came to you |
| **Second-party** | Engagement on a surface you paid for or published on: ad engagement, social, review sites, trade publications | Reliable, and attributable to a specific campaign |
| **Third-party** | Hiring, funding, leadership change, regulation, news | Contextual. Tells you *why now*, never that they are ready |

**The stacking rule: signals across categories beat volume within one.**

One person opening three emails is a weaker signal than two people showing up in two different
categories. Volume inside a single category is usually one curious individual, or a competitor
doing research. Spread across categories, from more than one person, is a buying group forming.

Score against states using your own thresholds from step 1:

- **Aware.** Multiple committee contacts, with paid engagement or an owned-content subscription,
  inside the awareness lookback.
- **Engaged.** Multiple contacts and multiple touchpoints across any signal category, inside the
  engagement window.
- **In market.** Multiple signals inside the high-intent window from multiple stakeholders, plus at
  least one genuinely high-intent action.

**Define your own high-intent action set from your own data.** Look at which pages and actions
actually preceded closed-won deals rather than assuming you already know. This is the validation
rule from step 1 applied to a specific question, and it is the only honest way to answer it.

### 9. Route the move, not the alert

On every state progression, do three things:

1. Update the CRM property with the state, the timestamp, and the signals that fired.
2. Create a task carrying **the derived next move**.
3. Notify the owner on a channel they actually read, **and have the notification mirror the task
   content.** A notification that carries less than the task is how the move gets lost.

**The task has to carry the move.** A notification that says "Acme moved to Hot" and stops has
handed the work back to a human who now re-derives everything from scratch, which is the job the
system existed to do. Derive it from four inputs:

```
next move  =  f( state , the signal that fired , the committee gap , the segment )
```

The output is a fully specified move, not a reminder. *"Get the plant-operations reference on a
call with the maintenance lead by Thursday, because they are the unengaged seat on a high-intent
account in the aerospace segment"* is an action. *"Follow up with Acme"* is not.

If one of the four inputs is missing, name it. A missing committee map is exactly why a next action
degrades into "follow up," and an honest blank naming the missing input beats a plausible guess.

**In an owner-operated business, loop the founder in at high intent, not at proposal.** They are
usually still the best closer and the most credible voice, and by proposal stage the account has
already decided how it feels.

### 10. Dedupe, suppress again, verify

Dedupe by domain against every existing list. Sweep suppression again on both domain and company
name, because a firm can enter under a trading name that does not match the domain you suppressed.
Verify every domain against the official site. **No fabrication, ever.** A plausible-looking domain
nobody checked is the most common way a fake company enters a real list.

### 11. Tier, and report the floor separately

Tier by fit and by confidence. Two axes, not one: how well the account fits, and how sure you are.
Flag geography separately so breadth stays dialable without a rebuild.

Then report the confident, free-pass **floor** and the full list **separately**. The floor is the
set that cleared every gate without a judgment call. It is always smaller than the real addressable
list, and presenting it as "the list" gets programs sized wrong in both directions. Say which
number is which, every time.

---

## Outputs checklist

- [ ] Stage thresholds set, with a written reason for every deviation from the starting values
- [ ] Cycle pulled as a distribution; expected dwell and silence thresholds derived from it
- [ ] **Every signal labeled hypothesis or trusted, and none promoted without this company's own
      win history behind it**
- [ ] Coverage ratio checked against the revenue target
- [ ] Suppression loaded before sourcing and swept again before load; direction of sale checked
- [ ] Size ceiling set and held
- [ ] Sourced from directories or network classification, not from enrichment lookalikes
- [ ] Enrichment run after sourcing; misses left alone; joined on the fed domain
- [ ] Audience-to-account ratio checked; single-account reach concentration checked
- [ ] Contact-level targeting layered from the CRM for live conversations
- [ ] Committee mapped by role tier, validated against engagement behavior
- [ ] **Committee gap tracked per account; buying-group depth reported weekly; nothing
      single-threaded reported as progressing**
- [ ] Signals sorted into three categories; scoring uses stacking, not volume
- [ ] High-intent action set derived from what actually preceded closed-won
- [ ] Routing carries the derived move; notification mirrors the task; missing inputs named
- [ ] Deduped by domain, every domain verified against the official site
- [ ] Tiered by fit and confidence; floor and full list reported separately
- [ ] Nothing contacted

## Anti-patterns

- **Installing a borrowed threshold and never checking it against a won deal.** The number is a
  hypothesis until this company's own history says otherwise.
- **Scaling stage windows as a fixed fraction of cycle length.** It looks rigorous and the ratio is
  not stable even across a single business's normal range.
- **Filling expected dwell or a silence threshold with a plausible default.** Missing cycle data is
  a blocker to name. Once a guess is in a config file it will be treated as measured forever.
- **Advancing a single-threaded account.** The most expensive reporting error in account-based
  selling.
- **Reporting breadth and calling it depth.** How many accounts engaged is not how many people
  inside one did.
- **Counting signal volume inside one category as intent.** That is one curious person.
- **Building the audience from the account list and never dividing.**
- Spreading budget evenly across a concentrated named-account list.
- Treating seniority as the committee model.
- **Routing a state change with no next move attached.** It moves the derivation back onto a human.
- **"Follow up" as a next action.** Name the seat, the asset, and the date.
- Using an enrichment tool's competitor data to find lookalikes. It returns the giants on your
  suppression list.
- Re-fetching a blocked directory instead of mining search summaries.
- Including an acquired firm, an enterprise parent, or an out-of-geography company.
- Fabricating a domain or a firm. Presenting the free-pass floor as the final list.

## Credit

Built and maintained by [Colony Spark](https://colonyspark.com). MIT licensed. If you build on it,
please keep the attribution.
