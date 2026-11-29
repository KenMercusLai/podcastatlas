---
title: "Remote Compute Export Controls / 境外远程算力管制"
type: concept
tags: [compute, export-controls, ai, united-states, china]
sources:
  - 3dfdbeaa-042f-4374-932f-49e16034e493-3dfdbeaa-042f-4374-932f-49e16034e493
last_updated: 2026-11-30
knowledge_schema: synthesis-v1
---

# Remote Compute Export Controls / 境外远程算力管制

## Definition
Remote compute export controls regulate access to advanced computing capacity outside the chip-export destination itself, treating overseas data-center service to covered end users as a potential extension of controlled hardware capability.

## Current Synthesis
The supplied source describes a regime that uses overseas data centers as compliance intermediaries. Providers must identify end users, aggregate relevant capacity, assess licensing duties, and disclose covered customers, while their dependence on future U.S. chip supply gives regulators leverage even when the compute is physically in a third country.

This can reach training and inference and can frustrate simple geographic or contractual fragmentation. The immediate burden falls most heavily on model developers or very large applications whose demand crosses the relevant threshold; smaller companies may remain outside the same scale trigger. Domestic accelerators, smaller models, new architectures, and diversified providers are possible responses, but none automatically replaces large, efficient training clusters.

## Key Claims
- Export control can follow access to computing capability rather than stop at physical chip shipment.
- Overseas data centers can bear end-user inquiry, aggregation, disclosure, and licensing duties.
- Future access to U.S. chips gives regulators leverage over third-country providers.
- Splitting orders across providers, affiliates, or locations may not avoid aggregation around one end user.
- Training and inference can both matter when rules focus on total computing capacity.
- The near-term burden is concentrated among large model companies and compute-intensive applications.

## Evidence
### Intermediary duties
- [[3dfdbeaa-042f-4374-932f-49e16034e493-3dfdbeaa-042f-4374-932f-49e16034e493]] describes licensing windows, customer disclosure, provider obligations, third-country cooperation, and chip-supply leverage.

### Threshold and response
- [[3dfdbeaa-042f-4374-932f-49e16034e493-3dfdbeaa-042f-4374-932f-49e16034e493]] reports a roughly 12-million-TPP threshold, an approximate H100 conversion, cross-provider aggregation, and possible domestic-chip or small-model responses.

## Counterevidence & Qualifications
The threshold, GPU conversion, grace period, covered countries, end-user aggregation, training/inference treatment, licensing process, and enforcement consequences are episode-reported and may concern a specific proposed or new rule rather than all remote compute. The source also discusses removed thresholds in another regulatory context; those claims should remain separated until the underlying instruments are compared. This page is not legal guidance.

## What Changed
- Created a concept for controls that follow remote capability beyond physical chip exports.
- Distinguished intermediary enforcement from assumptions about universal direct prohibition.

## Related Concepts
- [[BureauOfIndustryAndSecurity]] - agency identified with the control regime.
- [[AIExportControls]] - broader family of technology-access restrictions.
- [[AIComputeContinuity]] - operating need for reliable alternative compute paths.
- [[DomesticAIChipCatchUp]] - substitution response encouraged by restricted foreign access.
- [[ComputeControlCentralizationRisk]] - adjacent governance risk around centralized control over computing resources.
