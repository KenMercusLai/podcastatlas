---
title: "Goodhart's Law"
type: concept
tags: [measurement, incentives, economics, management]
sources:
  - the-laws-of-the-office-revisited
  - tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128
last_updated: 2026-11-30
knowledge_schema: synthesis-v1
---

# Goodhart's Law

## Definition
Goodhart's Law is the measurement failure pattern in which a measure loses validity when rewards, penalties, ranking, or control make improving the number a target in its own right.

## Current Synthesis
[[the-laws-of-the-office-revisited]] generalizes [[CharlesGoodhart]]'s monetary-policy observation through grocery cashier and British hospital examples. An items-per-minute target encouraged an unscanned item, while a hospital service target could move delay outside the measured window. In both, people protected a visible score without necessarily improving the underlying objective.

The public-benefits case in [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] raises the stakes. States face pressure to lower a SNAP payment-error measure that the episode says may omit wrongly denied applications. If aggressive denial improves the reported rate while excluding eligible recipients, measurement would not merely induce gaming; it would narrow the operative definition of program accuracy.

## Key Claims
- A useful measure can become unreliable when consequences make its number independently valuable.
- Gaming can involve manipulating recorded activity, moving failure outside the measurement window, or changing who enters the measured population.
- Public rankings, pay, discipline, penalties, and resource pressure increase incentives to optimize the proxy.
- A favorable metric can coexist with a worse underlying outcome when important harms are omitted.
- Design responses should combine multiple measures with qualitative review, adverse-outcome tracking, audit, and recourse.
- Goodhart's Law diagnoses an incentive risk; it does not prove that every target is gamed or that measurement is useless.

## Evidence
- Cashier throughput: [[the-laws-of-the-office-revisited]] reports that a public items-per-minute measure encouraged [[KennyMalone]] to let an unscanned item pass.
- Hospital waiting target: [[the-laws-of-the-office-revisited]] says a service target could shift a bottleneck beyond the measured window rather than improve care.
- SNAP error rate: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] says the discussed measure may omit wrongful application denials even as states face penalties for too many payment errors.
- Decision-support interaction: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] shows how automated flags can make a partial metric operational by focusing worker attention on suspected inconsistencies.

## Counterevidence & Qualifications
Targets can focus effort, expose delay, and improve consistency when they cover the real objective well and are paired with safeguards. The supplied sources do not establish how often either the British hospital or SNAP systems were strategically gamed, nor do they show that any named state intentionally denied eligible applicants to improve a score.

The SNAP claim is a risk pathway based on the metric boundary described in a short episode summary. Evaluating it requires the actual federal measure, state procedures, approval and denial data, appeals, and recipient outcomes.

## What Changed
- Extended the concept from workplace behavior and queue displacement to public-benefit eligibility and population exclusion.
- Added wrongful denial as an omitted outcome that can make a favorable error rate misleading.
- Connected metric pressure to automated triage and caseworker attention.

## Related Concepts
- [[CharlesGoodhart]] - economist behind the named measurement principle.
- [[WorkplaceMetricGaming]] - workplace behavior that protects a score rather than the objective.
- [[WorkplaceIncentiveDesign]] - broader design of metrics, deadlines, promotion, and norms.
- [[PublicBenefitsAIDecisionSupport]] - public-service case where a partial metric can shape automated triage.
- [[AutomationBias]] - human reliance mechanism that can transmit metric priorities into decisions.
- [[ResearchIntegrityIncentives]] - adjacent domain where consequential measures can distort behavior.
- [[EconomicWayOfThinking]] - broader analysis of behavior under incentives and constraints.
