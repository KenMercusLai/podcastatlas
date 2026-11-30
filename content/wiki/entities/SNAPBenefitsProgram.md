---
title: "Supplemental Nutrition Assistance Program / SNAP"
type: entity
tags: [united-states, public-benefits, nutrition, government]
sources:
  - tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128
last_updated: 2026-11-30
knowledge_schema: synthesis-v1
---

# Supplemental Nutrition Assistance Program / SNAP

## Overview
The Supplemental Nutrition Assistance Program, or SNAP, is the U.S. public-benefit program whose state administration is examined in [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]]. The episode focuses on payment-error review rather than the program's complete policy, eligibility, or funding structure.

## Current Profile
In the supplied source, [[Michigan]], [[Nevada]], and [[WestVirginia|West Virginia]] are spending millions of dollars on largely untested AI-supported review systems. The tools are intended to scan case files, flag possible overpayments, underpayments, or income inconsistencies, and direct caseworkers toward files for further examination. Officials say workers will continue to make eligibility and payment decisions.

The program's complex rules, federal error-rate pressure, and the possibility of severe consequences for recipients make this a high-stakes test of [[PublicBenefitsAIDecisionSupport]]. Accuracy cannot be reduced to finding more flags: wrongful denials, underpayments, explanations, appeal access, worker discretion, and recipient harm also matter.

## Key Characteristics
- SNAP administration combines complex eligibility and payment rules with state casework and federal oversight.
- The episode reports AI-supported review adoption in Michigan, Nevada, and West Virginia.
- Proposed tools prioritize or flag case files rather than formally making eligibility decisions.
- Relevant errors can include both overpayments and underpayments, not only suspected recipient fault.
- Program integrity and recipient access can diverge if the measured error rate excludes wrongful denials.

## Evidence
- Adoption and workflow: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] describes systems that scan files and generate flags or reports for caseworkers in three states.
- Decision boundary: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] attributes to state officials the claim that people, not AI, will approve or deny benefits.
- Measurement boundary: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] says the discussed error-rate measure may not count applications that are wrongly denied.
- Recipient stakes: [[tech-20261130-1130-mp-tech-pod-128-tech-20261130-1130-mp-tech-pod-128]] uses [[MichiganMIDASUnemploymentSystem|Michigan's MIDAS unemployment system]] to illustrate how benefits automation can contribute to denials, garnishments, and bankruptcy.

## Qualifications
The supplied document is a short structured podcast summary rather than federal rules, state contracts, system documentation, model cards, audits, case files, appeal records, or recipient-outcome data. It does not identify every vendor or establish how mature, accurate, or similar the three state systems are. MIDAS involved unemployment insurance and should not be treated as the same system as the new SNAP tools.

## What Changed
- Established SNAP as a canonical program entity for the wiki's public-benefits AI-governance branch.
- Added the three-state AI-supported case-review adoption snapshot.
- Recorded the distinction between payment-error measurement and wrongful-denial outcomes.

## Relationships
- [[PublicBenefitsAIDecisionSupport]] - high-stakes administrative workflow being introduced into SNAP review.
- [[AutomationBias]] - risk that caseworkers over-trust machine-generated flags.
- [[GoodhartsLaw|Goodhart's Law]] - explains why a penalized error metric may distort case-handling behavior.
- [[PublicBenefitsDataChillingEffect]] - adjacent access harm arising when people distrust benefit systems.
- [[GovernmentDataAccountability]] - oversight and recourse requirement for consequential use of recipient data.
- [[MichiganMIDASUnemploymentSystem|Michigan's MIDAS unemployment system]] - historical benefits-automation warning used by the source.
