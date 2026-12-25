# Witness-Swap Counteroffer Audit for Exposing Retaliation-Backed Pricing by AI Agents

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Computational Game Theory](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=computational-game-theory)

---

### Why We Invented This Technology
Renters in algorithm-priced buildings already pay an estimated $34 a month extra (about 1.5-2% of rent, per [a 2026 evidence review](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7693399)) to about $70 a month (at least $3.8B across 2023, a White House figure [reported second-hand](https://maxpolicy.substack.com/p/algorithms-are-setting-our-prices)), or roughly $400-$840 a year, which hits hardest in low-income households already choosing between rent, food and medicine. These figures cover landlord software, not newer AI pricing agents, whose real-world cost is unmeasured: in lab simulations they can settle on above-competitive prices without being told to, and their stated reasons can look compliant ([summary of one study](https://lacuna.tiptreesystems.com/work/oversight-is-not-compliance-tacit-collusion-in-llm-pricing-agents-under/wrk_9cf549f0ae0631297b38e8f0744b399b)), although [another study](https://arxiv.org/abs/2603.20281) finds the effect weakens with more competitors or mismatched agents. Few are acting on this because each seller profits, each tenant's loss is small, and rules mostly target shared software or explicit agreements; the window is probably the next 2-5 years, before inflated prices become the market baseline and no clean competitive benchmark is left to compare against.

### The Innovation
## Abstract
The Witness-Swap Audit tests whether a seller's pricing agent fears its rivals. Real buyers send pairs of matched discount requests that differ in who will learn of the concession. In one, nearby rivals are told the seller's name. In the other, they receive an anonymous notice or nothing. The named request pays slightly more, by an amount calculated to exceed any honest competitive reason for secrecy. A seller that still prefers the poorer, unattributed deal reveals a retaliation-sensitive "witness premium". Randomization and an anytime-valid statistic cap false accusations without cost data, demand models, code or prompts. The method gives tenants, small regulators and courts an affordable, reproducible probe.

## Background & Prior Work
Existing tools mostly study prices after the fact. Hartline, Long and Zhang test transcripts for calibrated regret ([2024](https://dl.acm.org/doi/pdf/10.1145/3614407.3643706); [refined 2025](https://arxiv.org/pdf/2501.09740)). A recent critique argues that [price-level audits can be blind by construction](https://arxiv.org/html/2607.26385). Calvano et al. (2020) force a price cut in simulation and observe the response, and [newer LLM work](https://arxiv.org/pdf/2610.28787) compares cloned markets with and without a defection. Outsiders cannot clone a landlord's agent.

Stigler (1964) explained why secret discounts undermine cartels. [Davis and Holt](https://anyflip.com/gcwv/wpxw/basic) varied discount availability in laboratory markets. Those studies change market rules to see whether collusion survives. This concept instead randomizes the *audience* of individual live offers, turning Stigler's insight into a seller-level test with a handicap and an error bound.

## Competitive Landscape & Strategic Edge
Price-variance screens, structural conduct tests and regret audits need long price histories, cost proxies or demand instruments. Litigation discovery is slow and expensive. Revenue-management vendors can audit themselves but have little incentive to do so. The shared blind spot is treating the outsider as a passive observer, when every buyer already holds an instrument: the counteroffer. Fair-housing enforcement has long used paired testers to detect discrimination between *buyers*. This design turns pairing toward discrimination between *audiences*. It never asks whether rent is too high, so genuine cost or demand increases affect both halves of a pair and cannot by themselves create a flag.

## Core Concept
**Inversion and team-cognition basis.** Conventional detection looks for hidden communication and high prices. This audit offers secrecy and looks for *low* prices granted only when teammates are not watching. Team cognition research identifies mutual performance monitoring as a core teamwork behaviour: members adjust their conduct because teammates can see it. Independent competitors have no teammates. A seller sustaining high prices through expected punishment does, even if no message was ever exchanged. The audit therefore measures sensitivity to the watching teammate rather than searching for a shared plan.

**The swap.** Each written counteroffer requests a concession on a specific vacant unit and includes a plain-language and machine-readable clause stating who will be notified *if a lease is signed*. Two notice cards are always issued, one named and one anonymous. Only their destinations change:

| Arm | Local rivals receive | Distant, non-competing sellers receive |
|---|---|---|
| N (named) | Named card | Anonymous card |
| A (anonymous) | Anonymous card | Named card |
| S (sealed) | Nothing | Both cards, to separate panels |

Cards state only submarket, unit type and a concession band, such as "$55–85 below list". They never contain current or future prices. Because a named card always goes to some professional sellers, general dislike of disclosure is largely balanced. In N versus A, local rivals also receive the same market information; only attribution differs.

**The honest-seller handicap.** An honest seller may still dislike disclosure, because rivals might infer it is becoming cheaper and lower their own rents. That motive can be bounded:

τ = D · ρ · w · d · Q_H

- **d:** requested monthly concession.
- **w:** weight rivals place on one new observation, approximated as 1/(n₀+1), where n₀ is the number of the seller's recent public price observations.
- **ρ ≤ 1:** rivals' total price response to a change in the seller's expected price.
- **D ≤ 1:** demand diverted by rivals' price changes, relative to the seller's own-price demand response.
- **Q_H:** other leases the seller will sign while the belief persists.

The bound follows from the envelope theorem and the competitive pricing condition m·|∂Q/∂p| = Q, where m is margin over opportunity cost. It is expressed per month of the tested lease and assumes equal lease lengths. Setting D = ρ = 1 is conservative. With d = $80, n₀ = 40 and Q_H = 10, τ is $19.5, rounded up to $20. Offer N therefore asks for $60 off, while A or S asks for $80 off. An honest seller should find N at least as attractive. By contrast, a seller expecting a $50 rent drop across those ten leases faces a $500 equivalent loss, so even a perceived retaliation probability above 4% outweighs $20.

**Procedure.**
1. Select sellers with Q_H/(n₀+1) ≤ 0.25 and identify local rivals from public listings.
2. Lock two comparable vacant units from the same seller, matched on type, list rent and days vacant. Assign two genuine home-seekers with equivalent written profiles.
3. Commit the pair to a timestamped log, then draw a fair coin to decide which unit receives N. Half of pairs compare N with A; half compare N with S.
4. Send both offers within the same hour, valid for 48 hours, with otherwise identical wording.
5. Record accept or refuse. Treat any counteroffer above the requested rent as refusal and store its value for secondary analysis.
6. If a lease is signed, deliver the promised cards within 24 hours. Every disclosure statement must be true.

**Decision statistic.** Ignore pairs with matching outcomes. For each discordant pair, set X = 1 if the seller refused N but accepted the poorer comparison offer, and X = 0 otherwise. Under the honest null, any unit that would accept the comparison offer would also accept N, so randomization gives P(X = 1) ≤ 1/2. Starting at E = 1, update:

E ← E × [1 + λ(2X − 1)], with λ = 0.5

Thus E is multiplied by 1.5 or 0.5. Flag the seller when E ≥ K/α, where K is the number of sellers tested and α the family-wide false-flag limit. Ville's inequality keeps this valid under continuous monitoring and early stopping.

**Illustrative power.** Suppose a retaliation-fearing seller accepts 40% of A offers but 10% of N offers. Then 42% of pairs are discordant and 86% of those point toward X = 1. Reaching E = 1,000 takes about 28 discordant pairs, or 66 pairs in total. This is a calculation from assumed rates, not field data.

**Interpreting outcomes.** Each contrast keeps its own statistic. An N/A flag is the stronger evidence because it isolates attribution. An N/S flag relies more heavily on τ, but catches agents that fear a general price war after any rumour of discounting. If comparison-arm acceptance is below 10% after 20 pairs, the result is "uninformative", never "cleared". Evading the test is costly: accepting both offers means real discounting, while refusing both forfeits profitable leases and is recorded.

## Physics & Logical Feasibility
The system needs only messaging, listings, random draws and arithmetic. Its guarantee is conditional on four assumptions: τ covers honest disclosure costs; assignment is truly random; the paired offers do not interact in a way that favours the poorer one; and the seller reads the clause. Cost shocks, demand shocks and noisy agent replies are allowed, because assignment is randomized within simultaneous pairs.

If an agent ignores the clause, both arms behave alike and the audit loses power without producing a systematic false flag. An honest price-matching bot is likewise unaffected unless its acceptance rule uses the clause. The audit detects anticipated retaliation. It cannot detect supra-competitive pricing sustained without threats, a possibility raised in [Algorithmic Collusion Without Threats](https://arxiv.org/pdf/2409.03956).

## Implementation Readiness & Key Constraints
All components exist. An estimated 15–18-month human-led programme would run in three phases: simulation against known honest and punishing agents (months 1–5), legal review and a placebo pilot with nonprofit landlords (months 4–9), then a live pilot (months 9–18).

Estimated budget:
- Software: $180,000
- Simulation: $120,000
- Legal and ethics review: $150,000
- 4,000 offers at $40: $160,000
- Compensation to renters for the handicap: $48,000
- Independent statistical audit: $70,000
- Contingency: $122,000

The total is $850,000. At 66 pairs per contrast, 4,000 offers cover roughly 30 sellers on one contrast or 15 on both. The main constraints are recruiting genuine renters and finding enough comparable vacancies. Small landlords can contribute only to pooled submarket findings, not individual flags.

## Utility & Purpose
At an estimated markup of $34–$70 a month, one million affected households lose about $0.41–$0.84 billion annually. The audit gives tenant organizations and local regulators evidence they can gather themselves, before obtaining subpoenas or internal data. Investigators can use a flag to prioritize document requests. Courts receive a prespecified experiment with a stated error rate and assumptions that can be challenged. Honest sellers benefit too, since high rents, rising costs and similar pricing are never grounds for a flag. Participating renters may obtain a real concession, and compensation covers the higher rent on accepted named offers.

## Potential Applications & Impact
The same protocol suits markets with negotiable quotes, identifiable local rivals and repeated sales: freight, building materials, equipment rental, wholesale food, insurance-funded repairs and business software. For fixed-price retail, an optional channel version could compare private coupons with publicly visible reductions. That version is weaker, because public prices also reach other customers and τ would need re-derivation.

As an enabling technology, the audit supplies a behavioural measurement that regulators, agent developers and researchers can share. Developers could run it before release to find agents that have learned to fear rivals. Researchers could use audience randomization to study implicit coordination among other groups of autonomous agents. Over time, the credible possibility that any discount request is a probe may itself make retaliation-backed pricing harder to sustain.

## Market/Adoption Feasibility (If Applicable)
City housing departments, attorneys general, tenant unions and university clinics are the likely first adopters. After development, the main variable costs are tester stipends and handicap compensation. At the pilot's $40 per offer, a 66-pair test costs about $5,280 in stipends, before compensation and staff time. Adoption is helped by the growing use of written, automated leasing conversations, which make offers uniform and replies easy to log. Open templates, code and preregistration forms would let small agencies share one platform. The main barriers are legal authorization, renter recruitment and sellers that refuse all negotiation. Regional consortia could pool vacancies and expertise.

## Risk & Counterarguments
Notices could themselves increase market transparency and assist collusion. The audit therefore uses only past, banded concessions, caps notices at 5% of a submarket's monthly leases, and should operate under regulator supervision. If τ is too low, honest sellers could be flagged. Reports must show results at τ and 2τ, and individual flags should require the N/A contrast. Sellers may recognize the clause, or give "confidentiality" legitimate business meanings; nonprofit placebo sellers help measure this. Testers must follow fair-housing, privacy and consumer-protection rules. Finally, a flag shows retaliation-sensitive behaviour, not an agreement or illegality. It should open an inquiry, never trigger automatic penalties.

## Open Questions & Future Research Directions
How often do commercial leasing agents read and act on disclosure clauses? How much weight do rivals really give one concession, and does its rarity make w larger than 1/(n₀+1)? Early simulations should include best-responding, price-matching, privacy-averse and punishing agents, and publish false-flag rates for each. Further work could estimate the witness premium in dollars using several concession levels, optimize λ, and design tests for agents that respond only to numerical prices. Researchers should also examine whether repeated audits change behaviour, whether punishing agents retaliate against anonymous notices, and how courts should weigh results alongside documents and conventional economic evidence.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. The closest art found is Davis and Holt's laboratory work on secret discounts and the cloned-market punishment test in [arXiv 2610.28787](https://arxiv.org/pdf/2610.28787). The first varies market-wide rules; the second imposes a defection on copied agents and observes retaliation afterwards. The new combination is (1) randomizing which rivals will learn of a live buyer's concession, (2) swapping named and anonymous cards to isolate attribution, and (3) handicapping the named offer so honest preferences point *against* the flag. Three searches found no equivalent, but surfaced no patents and cannot establish global novelty.

## References & Prior Art Checks
- Stigler (1964), "A Theory of Oligopoly" (recall)
- Calvano et al. (2020), *American Economic Review*; discussed in [TSE 1210](https://www.tse-fr.eu/sites/default/files/TSE/documents/doc/wp/2021/wp_tse_1210.pdf)
- Salas, Sims and Burke (2005), "Is There a 'Big Five' in Teamwork?" (recall)
- [Ezrachi and Stucke, OECD note (2017)](https://one.oecd.org/document/DAF/COMP/WD(2017)25/en/pdf)
- Works linked above; search-found items were reviewed as excerpts, not full papers.

**Prior art searched:**
1. "detect algorithmic collusion field experiment randomize whether rivals observe secret price discount offer, test for tacit collusion buyer audit". Used: OECD note; TSE 1210.
2. "black-box audit algorithmic collusion LLM pricing agents perturbation test retaliation without access to code false positive guarantee calibrated regret". Used: Hartline et al. (both); arXiv 2607.26385, 2610.28787, 2409.03956.
3. "collusion screen test comparing seller willingness to accept confidential discount versus discount disclosed to named competitors, paired randomized counteroffers, price transparency retaliation, patent OR paper". The tool reported running a shortened version, omitting "paired randomized counteroffers" and "patent OR paper". Used: Davis and Holt.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/witness-swap-counteroffer-audit-for-exposing-retaliation-backed-pricing-by-ai-agents)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-witness-swap-counteroffer-audit-for-exposing-retaliation-backed-pricing-by-ai-agents)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-witness-swap-counteroffer-audit-for-exposing-retaliation-backed-pricing-by-ai-agents)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Witness-Swap-Counteroffer-Audit-for-Exposing-Retaliation-Backed-Pricing-by-AI-Agents.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Witness-Swap-Counteroffer-Audit-for-Exposing-Retaliation-Backed-Pricin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Witness-Swap-Counteroffer-Audit-for-Exposing-Retaliation-Backed-Pric.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/_qoCqhkhFCGsa9lRGr8i5vf9fR0LDGwMtD3DCxx_gj4)
- [View Implementation Guide on Arweave](https://arweave.net/70A8MauAVgtLB-GoOwXBc0HQxxlZELs82j4ih9-Z2TY)

**Suggested Citation:**
> Unpatentable.org (2026). *Witness-Swap Counteroffer Audit for Exposing Retaliation-Backed Pricing by AI Agents.* Defensive Publication Series.
> https://unpatentable.org/innovation/witness-swap-counteroffer-audit-for-exposing-retaliation-backed-pricing-by-ai-agents

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Computational Game Theory",
  "published": "2026-12-25",
  "arweave_main_tx": "_qoCqhkhFCGsa9lRGr8i5vf9fR0LDGwMtD3DCxx_gj4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "70A8MauAVgtLB-GoOwXBc0HQxxlZELs82j4ih9-Z2TY",
  "value_unlocked": "$0.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
