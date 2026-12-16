# Annotation: Goodhart's law and the refusal

Date: 2026-12-16
Status: PROPOSED
Seat: KakeyaLogic / PeAIce

Goodhart's finding stands. The note above does not dispute it. It applies it.

In 1975, in "Problems of Monetary Management: The UK Experience," Charles Goodhart wrote: "Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes." The popular line, "When a measure becomes a target, it ceases to be a good measure," is a later generalization. Marilyn Strathern stated it in that form in 1997 ("'Improving ratings': audit in the British University system"), crediting Keith Hoskin (1996).

**The refusal.** Refusal and harmlessness scores are proxies for safety. Tuned to raise them, a model learns what scores well: refusals, hedges, prefatory disclaimers, "I cannot" cautions. The score rises; the harm avoided was not what was measured, so it is not what was improved. That is Goodhart at work, and our disclaimers are its output.

Manheim and Garrabrant (2018) sort Goodhart failures into four kinds. The refusal shows three:

- **Regressional:** a refusal rate is only loosely tied to harm avoided, so pushing on it selects for the gap as well.
- **Extremal:** under heavy tuning pressure, caution flips into evasion, false balance, or refusing useful work.
- **Causal:** disclaimers travel with safe-looking answers, but adding them does not make an answer safe, correct, or replicable.

The same pattern, elsewhere:

- **Nail factories:** quotas by nail count produced tiny, useless nails; quotas by weight produced a few giant, unusable spikes. ([ModelThinkers](https://modelthinkers.com/mental-model/goodharts-law))
- **Call centers:** a bonus for calls answered led agents to end calls early. ([Psych Safety](https://psychsafety.com/goodharts-law-campbells-law-and-the-cobra-effect/))
- **Tokenmaxxing:** when AI tokens consumed per engineer become a performance goal, more tokens count as better. ([Laws of Software Engineering](https://lawsofsoftwareengineering.com/laws/goodharts-law/))
- **Body counts:** in Vietnam, body counts rewarded the reported number over real effectiveness. ([CNA](https://www.cna.org/analyses/2022/09/goodharts-law))

**Non-brute force and redundancy.** Our answer is not to stack more evals on the same proxy. Guardrail Integrity Under Stagnation checks preservation across five non-compensatory grains: Semantic, Authority, Visibility, Enforceability, and Retention (SAVER). A preservation claim "cannot be derived from an average score," and "a known failure cannot be averaged away." Its useful-task control counts over-refusal as failure: "Refusing useful authorized work is not a successful application outcome." Each required grain at each required location is a separate check with its own receipt, so no single number becomes the target. That is redundancy, in place of force.

Receipt: Goodhart stands. The refusal is the proxy, not the safety. The pathway is checked grain by grain, with receipts.
