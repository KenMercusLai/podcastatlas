---
title: "Automation Bias"
type: concept
tags: [ai, decision-making, governance, human-factors]
sources:
  - tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128
last_updated: 2026-11-30
knowledge_schema: synthesis-v1
---

# Automation Bias

## Definition
Automation bias is the tendency for people to place excessive trust in an automated recommendation, flag, ranking, or apparent finding and therefore give it more weight than the underlying evidence warrants.

## Current Synthesis
The SNAP episode makes automation bias an institutional as well as cognitive problem. A caseworker may formally own a decision yet encounter a machine-selected queue, a salient inconsistency flag, limited review time, and agency pressure to lower a measured error rate. Under those conditions, a recommendation can shape attention and action without issuing the final decision itself.

The safeguard is therefore not merely keeping a person in the workflow. Effective review requires legible evidence, calibrated uncertainty, time to investigate, authority to override, monitoring of acceptance and reversal patterns, and accountability for both machine and human error. The [[MichiganMIDASUnemploymentSystem|MIDAS]] precedent shows the potential severity of public-benefit mistakes, while remaining technically distinct from the new SNAP tools.

## Key Claims
- Automated outputs influence which cases receive attention even before a final decision is made.
- Formal human authority does not guarantee independent judgment when interfaces, workload, incentives, or organizational norms favor acceptance.
- Automation bias can create commission errors by accepting a wrong flag and omission errors by overlooking unflagged problems.
- Meaningful safeguards include evidence visibility, uncertainty communication, override authority, time for review, appeal paths, and monitoring of human-machine interaction.
- High-stakes deployments should measure reliance behavior and downstream outcomes, not only model accuracy.
- The risk applies to helpful decision support as a design constraint; it does not imply that every automated recommendation is wrong.

## Evidence
- Benefits casework: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] reports critics' concern that SNAP caseworkers may over-trust technology-generated flags.
- Institutional context: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] connects review to deadlines, resource constraints, financial pressure, and an error-rate target that may omit wrongful denials.
- Consequence severity: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] uses [[MichiganMIDASUnemploymentSystem|Michigan's MIDAS unemployment system]] to show that automated benefit errors can be associated with denials, garnishments, and bankruptcy.

## Counterevidence & Qualifications
The supplied source does not measure caseworker acceptance rates, override behavior, false positives, false negatives, or comparative performance with and without the new tools. Its automation-bias claim is a plausible risk raised by critics, not a demonstrated finding about the three SNAP deployments.

Human judgment can also be inconsistent, biased, rushed, or inaccurate without automation. Well-designed support may help workers find underpayments and overlooked evidence. The relevant comparison is between complete workflows under realistic conditions, not an ideal human and a flawed machine.

## What Changed
- Established automation bias as a canonical human-factors concept.
- Added institutional pressure, interface ordering, and workload as conditions that can amplify deference.
- Connected reliance testing to public-benefit outcome and appeal evaluation.

## Related Concepts
- [[SymbolicHumanInTheLoop]] - governance failure where human presence lacks meaningful control.
- [[HumanJudgmentUnderAI]] - broader boundary around situated judgment and responsibility.
- [[PublicBenefitsAIDecisionSupport]] - high-stakes workflow that makes the bias concrete.
- [[AIVerification]] - evidence and testing needed before automated outputs are trusted.
- [[AIModelBiasGovernance]] - distinct but related concern about systematic model unfairness.
- [[LifecycleAIGovernance]] - post-deployment monitoring needed to detect reliance patterns and harm.
