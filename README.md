# Target List Build

**An open method for building a named-account universe, finding the buying committee inside each
account, and setting in-market thresholds that get validated against your own wins instead of
borrowed and left unchecked.**

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Built by Colony Spark](https://img.shields.io/badge/built%20by-Colony%20Spark-ff5a1f.svg)](https://colonyspark.com)

**Every account-scoring model rests on a threshold: the rule that decides an account is worth
acting on.** Ours is three or more buying signals in seven days from two or more people on the
account, so one person clicking around never trips it alone. Cross that line and we treat the
account as in-market.

**Do not just copy that number.** It works on the accounts we run it against, and that is all we can
honestly claim: there is no study behind it, because we never ran one. It is a working default that
has held up in practice, a weaker thing than a number you have actually measured.

**An unvalidated threshold is a hypothesis, not an indicator.** It earns that word only once your
own history shows it fires *before* your wins, not after. Most programs never run that check, so a
borrowed guess hardens into fact and nobody can later explain why the alert goes off when it does.

**The useful part of this method is not our numbers. It is the procedure for replacing them with
yours.**

## Contents

- [The three defects this catches](#the-three-defects-this-catches)
- [What it does](#what-it-does)
- [The three checks worth running today](#the-three-checks-worth-running-today)
- [Use it](#use-it)
- [Who it is for](#who-it-is-for)
- [Contributing](#contributing)
- [Credit](#credit)
- [License](#license)

## The three defects this catches

**1. The audience was gated on companies but never on people.** Fifty named logos get handed to an
ad platform, come back as tens of thousands of individuals, and the budget spreads until nobody
sees anything twice. Then the program gets judged on creative.

**2. The thresholds were never validated.** Borrowed from an article, installed, and never checked
against a single won deal. A scoring model nobody has tested is a dashboard, not a measurement.

**3. Accounts get reported as progressing while one human is engaged.** In a six to ten person
committee, one contact is a relationship, not an account. Programs that skip this report healthy
pipeline right up until the quarter closes.

Two more that cost real money: **direction of sale inverted** (if you sell to vendors who sell into
an industry, the operators in that industry are your customers' buyers, not your prospects), and
**reach concentrated in one logo** (a single large enterprise can swallow much of your delivery on
headcount alone; on one engagement we measured one account taking 37% of available reach).

## What it does

[`SKILL.md`](SKILL.md) is the whole method, in eleven steps.

| Step | What it covers |
|---|---|
| 1 | **Set thresholds, derive dwell from the cycle, then validate both against real wins.** Includes the coverage ratio that tells you if the list is big enough |
| 2 | Suppression gate, run twice, plus the direction-of-sale check |
| 3 | Source the universe from published directories or a classified network |
| 4 | Where enrichment belongs, and what it cannot do |
| 5 | **Size the committee before building the audience** |
| 6 | Map the committee by role rather than seniority, validated against behavior |
| 7 | **Track the committee gap, and report buying-group depth as a number** |
| 8 | **Score on signals stacked across categories, not volume within one** |
| 9 | **Route the move, not the alert** |
| 10 | Dedupe, suppress again, verify every domain |
| 11 | Tier, and report the floor separately from the list |

Built for considered, committee-driven purchases. The industrial cycles it was developed against
run roughly 130 to 210 days, sometimes longer, with six to ten people involved.

Connect the CRM directly where you can. If it exposes an API or an MCP server, derive from it
rather than asking for a spreadsheet, and pull closed-lost as well as closed-won. The losses carry
the disqualifiers and the committee gaps, and an export usually omits them.

## The three checks worth running today

**1. Divide your audience by your account count.**

> Take 50 named enterprise accounts. Built by broad job function that can resolve to something on
> the order of 20,000 people, which is 400 per account. Built by specific title instead, the same
> 50 accounts can resolve **higher**, not lower, because title matching runs loose across a bigger
> surface.
>
> Neither number is a buying committee. A real one is more like six to ten people, which across 50
> accounts is a few hundred. The numbers above are round for readability. Run the division on your
> own.

If the result is far larger than a plausible committee, the audience is not built on the committee,
and no amount of creative testing fixes it.

**2. Ask which of your scoring thresholds has ever been checked against a won deal.**

Not "does it feel right." Has anyone gone back through closed-won and confirmed that the signal
fires *before* those deals close? If the answer is no for all of them, every number in your scoring
model is currently a hypothesis wearing a uniform. That is fine as a starting position and a
problem as a permanent one.

**3. Count the engaged seats on every account you are calling hot.**

If the answer is one, it is not hot. This check takes an afternoon, and it is the one most likely
to change what you think your pipeline is worth.

## Use it

**As an audit.** Read [`SKILL.md`](SKILL.md) and run the outputs checklist against a list already
in production. The checklist is the fastest way in.

**As a Claude Code skill.** Drop [`SKILL.md`](SKILL.md) into your project's
`.claude/skills/target-list-build/` directory, then ask Claude to "build a target list" or "map
accounts and buying committees." It works better with your CRM connected, because then it derives
instead of asking.

**With any capable model.** The method is plain markdown. Paste [`SKILL.md`](SKILL.md) as the
instructions, hand it your closed-won and closed-lost, and work through the steps.

## Who it is for

Anyone running ABM or named-account outbound into a concentrated market: GTM leads, demand gen and
ABM managers, founders running their own pipeline, and consultants who inherit somebody else's list
and need to audit it fast.

Built for **considered, committee-driven B2B purchases** with a bounded universe of named accounts,
the kind with long cycles where the same fifty logos matter for years. Weak fit for high-volume SMB
motions where the universe is unbounded and one person decides.

## Contributing

Found a sharper rule, a defect the method misses, or a check that saved you money? Open an issue or
a PR. See [`CONTRIBUTING.md`](CONTRIBUTING.md). Ran it on a real list and got a good or a bad
result? Examples are welcome, and they calibrate the method faster than the wins do.

## Credit

Built and maintained by **[Colony Spark](https://colonyspark.com)**, a GTM systems architect for
industrial vendors. See also the
[Revenue Messaging Framework](https://github.com/bmurphy201/revenue-messaging-framework), the
messaging and positioning audit that runs alongside this one.

If this is useful, a star helps, and a link back to https://colonyspark.com is appreciated.

## License

[MIT](LICENSE) © Colony Spark. Fork it and build on it.
