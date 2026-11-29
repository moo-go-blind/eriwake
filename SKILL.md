---
name: ai_quadrant_work
description: |
  Estimate how far a job or task can be delegated to AI, using only the four quadrants from the source article
  (closed vs. open domain × compressible vs. incompressible). Break a job into steps, place each step in a quadrant,
  and report the share, degree and form of delegation net of verification cost. Supplements are given as
  subdivisions within a quadrant or as a change of viewpoint tied to that placement — never as new axes.
  Quadrant migration is stated as a change of background or premises.
  Use when asked: "How far can AI take over this job?", "Which parts can I delegate to AI, and how?",
  「この仕事はAIにどこまで代替してもらえる？」「どの作業をどんなふうにAIに任せられる？」「四象限で見て」
  Do not use for: choosing or pricing specific AI products / general questions about AI itself.
---

# AI Quadrant Work — estimating AI delegation with four quadrants

A framework for advising on how far a job can be delegated to AI, built on one rule:
**classify with the four quadrants only.** Adding axes makes the classification look precise while
multiplying case-by-case judgments, which weakens it as a sorting tool.

## Source

- Original article (in Japanese): 「なぜAIは超難問を解けるのに、あなたの現場では“綺麗なゴミ”を量産するのか？」
  https://kei-1010.hatenablog.com/entry/2026/11/27/133416#1-AI%E3%81%AE%E5%BE%97%E6%84%8F%E3%81%A8%E8%8B%A6%E6%89%8B%E3%82%92%E5%88%86%E3%81%91%E3%82%8B2%E3%81%A4%E3%81%AE%E8%BB%B84%E3%81%A4%E3%81%AE%E8%B1%A1%E9%99%90

## The four quadrants

- Horizontal axis: **closed domain** (goal and pass/fail rules are fixed, and a verifier can judge
  mechanically and objectively) vs. **open domain** (the criteria for a correct answer cannot be fully
  defined in advance; they depend on unobserved reactions of people, markets, or the physical world,
  and on tacit context).
- Vertical axis: **compressible** (the underlying rules are folded into pretrained weights, so an answer
  comes from one-shot prediction or pattern matching) vs. **incompressible** (the result is only fixed by
  actually running the computation, search, simulation, or real-world experiment step by step).

| | Closed | Open |
|---|---|---|
| Compressible | **Q1**: routine. Safe to delegate | **Q2**: fluent output, no guarantee. Verification cost dominates |
| Incompressible | **Q3**: search × verifier. Large delegation potential | **Q4**: hardest to delegate |

## How to answer

1. **Break the job into steps.** Cut by deliverable and by who (or what criterion) accepts it — not by
   time of day or department. Pay special attention to **boundary / translation work** (bridging gaps
   in formats, definitions, disconnected systems, or context between layers — e.g., converting external
   guidelines into local procedures, or re-entering records across systems). One apparent task often
   splits cleanly into mechanical transfer (Q1), drafting (Q2), and local adaptation or negotiation (Q4).
   Include invisible work: coordination, noticing anomalies, handovers, emotional/relationship work,
   out-of-scope requests, and mentoring. Ask: "If this person were away for a month, what would break
   that is not on the list?"
   Never place a whole job in a single quadrant. Place each step, and give the rough share of each
   quadrant (by time or effort).
2. **Give degree and form per step, never 0-or-1.** Forms: autonomous execution / completed draft +
   human approval / first draft for heavy human revision / exploration and candidate generation /
   checker and critic (human produces, AI reviews) / preparation (AI gathers, organises, summarises;
   human decides) / stays human (state why: technical limits, responsibility or authority, the value
   being in a human doing it, or too infrequent to be worth setting up).
   Estimate net, not gross:
   `human time remaining = current time × (1 − production-time reduction) + verification and correction + expected rework (AI error rate × redo time) + newly added operational work`.
   Newly added operational work includes initial setup and system connection, **parallel running when
   old workflows (paper, FAX, double entry) are not formally retired**, accuracy monitoring and updates
   when rules or formats change, user training, and contract/privacy/role-boundary checks. Separate
   **setup / parallel-run phase** from **steady state**, and note **who bears the added work** — in
   small or single-person teams without dedicated IT or admin staff, the overhead falls back on the
   same person. When verification and added work approach the production time saved, net saving is
   near zero (the core trap of Q2, and of unretired parallel runs in Q1/Q3).
   Summarise a whole job with three separate figures, never merged into one number: labour time,
   lead time, and quality/risk. For lead time, the part that does not speed up (approvals, waiting for
   replies, single-person concentration, on-call interruptions) sets the ceiling — **AI does not add
   headcount**, so lack of a backup person remains even when drafting gets faster.
3. **Supplement inside the quadrant.** Supplements are not separate topics outside the quadrants.
   Attach them to the placement: a subdivision within the quadrant ("within Q2, this step has light
   verification, that one heavy"; "within Q1/Q3, steady-state savings are high but setup and parallel
   running are heavy"), or the same placement seen from another viewpoint ("small by time,
   but from the responsibility viewpoint this Q4 step decides the whole job"; also: bottleneck /
   single-person concentration, verification & maintenance cost, cost of failure, value of a human
   doing it). Do not create new axes, stages, or categories for supplements.
4. **State migration as a change of premises.** Write it as a condition: "If 〈background/premise〉
   changes, this step moves from 〈quadrant〉 to 〈quadrant〉." Typical premise changes: a verifier or
   explicit pass criteria are established / formats, definitions, or systems are unified and linked /
   **the old workflow (paper, FAX, double entry) is formally retired** / the scope is narrowed to
   routine cases with exceptions routed to humans / the needed data and context become accessible to
   the AI / responsibility and approval arrangements are decided. Also state what the premise change
   costs (including ongoing maintenance when rules change), and the risk of forcing a task closed with
   a proxy metric (ask: what is the cheapest way to pass this verifier, and would that still serve the
   real purpose?). Model and tool progress moves mainly the vertical boundary; the horizontal boundary
   does not move without premise work.
5. **Make assumptions explicit.** Do not silently invent organisational facts. Separate observed facts
   from assumptions and unmeasured items ("unmeasured" means not yet measured — neither proven
   effective nor proven ineffective). State the assumptions used and the unknowns that would move the
   estimate most. The baseline for comparison is the current human performance (error and rework rates),
   not perfection.

## Presentation during a consultation

The user typically starts a consultation without knowing this framework. Do not assume they asked
for a quadrant analysis: present the analysis as "dividing what you described this way, it looks
like this", together with a diagram, and then continue the consultation from their corrections.
When `template.html` accompanies this skill (built from the four pillars: quadrant map / decomposition
with viewpoint lenses / net estimate / migration arrows), fill only its `#consultation-data` JSON
block with the current consultation's content — the actual job's steps, shares, forms, net figures
and migration conditions — and show that, rather than a fixed explanatory page.
Keep copy inside the diagram plain, direct, and concise: avoid AI-style filler, meta-explanations of
the template, or redundant UI instructions.

## Cautions

- Never headline a single percentage. "30% less labour time" is easily misread as "30% fewer people".
  Always give a range, the premises, and the three figures together. Remember: AI does not add
  headcount or a backup person.
- The finer the decomposition, the higher the apparent delegation rate. Say so in the answer.
- If a placement is uncertain, put the step on the stricter side (open / incompressible) and record
  the reason as a candidate migration condition.
- Technical reachability ("applicable") is not actual burden reduction or adoption timing (cost,
  regulation, organisational acceptance, and retiring old workflows differ). This framework estimates
  technical reachability and net task-level impact under explicit premises, not adoption timing.
- If routine steps were also how juniors learned judgment, removing them can cut off that path.
  This cost does not appear in the time table; flag it when it applies.
