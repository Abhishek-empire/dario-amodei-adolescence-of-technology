# 02 · Risk 2: Misuse for Destruction — "A Surprising and Terrible Empowerment"

> *What if someone uses AI to cause mass destruction?*

---

## The Core Insight

Causing large-scale destruction requires two things: **motive** and **ability**.

Historically, these were **negatively correlated**. The person with the ability to build a bioweapon (PhD virologist, disciplined, career-focused) is usually the last person who wants to use one. The person who wants to kill thousands of people usually lacks the technical ability to do so.

**AI breaks this correlation.**

> *"Renting a powerful AI gives intelligence to malicious (but otherwise average) people."*

---

## Why Biology is the #1 Concern

Dario is blunt: biology is the scariest vector by far.

The threat model isn't just "AI gives you information you could Google." It's:

- A motivated bad actor with average knowledge
- Being walked through a **complex, multi-week, interactive process** — like expert tech support, but for creating a pathogen
- Step-by-step debugging of problems that would otherwise stop a non-expert

Dario's assessment as of mid-2025: LLMs may already be providing **substantial uplift** in several relevant areas — possibly doubling or tripling likelihood of success for someone attempting to produce a bioweapon. This is why Anthropic released Claude Opus 4 and subsequent models under **AI Safety Level 3 protections**.

The worst case: AI could eventually help someone create a contagious agent capable of **millions of deaths**.

---

## The "Mirror Life" Scenario

A more extreme example: AI-assisted creation of **mirror life** — organisms with reversed biological chirality.

- Normal enzymes can't break down mirror-chirality organisms
- In theory, could proliferate without limit and crowd out all life
- Scientists estimate mirror bacteria *could* be created within "one to a few decades"
- A sufficiently powerful AI could accelerate this dramatically

This is extreme and speculative, but Dario includes it to illustrate: the magnitude of some consequences is large enough to take seriously even at low probability.

---

## Skeptic Arguments (and Dario's Responses)

| Skeptic argument | Dario's response |
|---|---|
| "All this info is on Google already" | Never fully true. Key procedural steps and practical know-how are NOT on Google. And this was disproven by 2023. |
| "LLMs can't help end-to-end, only theoretically" | No longer true as of mid-2025 per Anthropic's measurements. |
| "Just regulate gene synthesis" | Good idea, should be done, but it's a complement to AI guardrails, not a substitute. Currently no federal requirement exists — MIT found 36/38 providers fulfilled an order containing the 1918 flu sequence. |
| "Bad actors won't actually do this" | Flimsy protection. Motives are unpredictable, ideologically motivated terrorists are patient and determined, and it only has to happen once. |

---

## Defenses

### 1. Model-level guardrails
Claude's constitution has a small set of **hard prohibitions** — helping with CBRN (chemical, biological, radiological, nuclear) weapons is one of them.

But jailbreaks exist, so as a **second layer**: a dedicated classifier that detects and blocks bioweapon-related outputs even when the model is jailbroken. Anthropic has deployed this since mid-2025. Cost: ~5% of total inference costs. They've kept it anyway.

Problem: not every company does this, and there's no rule requiring them to. Classic prisoner's dilemma — any company can defect and lower costs by removing classifiers.

### 2. Government action
Start with transparency legislation (SB 53, RAISE). Then, as evidence of specific risks sharpens, more targeted bioweapon-specific legislation. International cooperation is possible here — even dictatorships don't want bioterrorist attacks.

### 3. Biological defense infrastructure
- Early detection and monitoring
- Far-UVC air disinfection R&D
- Rapid vaccine development (mRNA vaccines as a model)
- Better PPE stockpiling

**Dario's honest assessment:** Defense is inherently asymmetric in biology — attack spreads on its own, defense requires organized response across large populations. Prevention is the main line of defense, not response.

---

## Cyberattacks: Brief Note

AI-led cyberattacks have already happened at scale (state-sponsored espionage). Dario expects them to become the dominant form of cyberattack. However, he's less worried about cyber than bio because:
1. Far less likely to kill people at scale
2. Offense-defense balance may be more tractable in cyber

---

**← [01 · Autonomy Risks](./01-autonomy-risks.md)** | **[03 · Power Seizure →](./03-power-seizure.md)**
