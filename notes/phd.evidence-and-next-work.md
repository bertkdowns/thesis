---
id: phdevidenceandnextwork
title: Thesis Evidence and Next Work
desc: Evidence matrix, claim boundaries, and prioritised experiments for the proposed thesis.
updated: 1784947478307
created: 1784947478307
---

# Thesis Evidence and Next Work

This note turns [[phd.review-current-position]] and [[phd.proposed-thesis-structure]] into an evidence plan.

## Claim-evidence matrix

| Proposed claim | Current evidence | Current strength | What is missing |
| --- | --- | --- | --- |
| Canonical specifications make equation-oriented models easier and safer to reformulate | `pyomo-replace` implementation, structural checking, tests, and Ahuora integration | Implemented method | Multi-model benchmark, ordinary fix/unfix baseline, invalid-replacement benchmark, user-effort evidence |
| Previous successful states improve repeated-solve reliability and speed | Quantitative evaporator experiment in [[ahuora.initialisation-storing-previous-model-state]] and platform state persistence | Strong single-case evidence | Repetitions, more models, perturbation sweeps, pinned environment, structural-change cases |
| Continuation can recover feasible solutions that direct solution misses | Three-effect evaporator reaches a failed 1 kg/s target through 0.1 kg/s steps in [[phd.2026-february-update]] | Compelling observation | Formal direct/warm-start/homotopy comparison and adaptive-step evaluation |
| Process-aware diagnostics make failures more understandable | Heat-pump physical diagnostics and evaporator structural graphs | Implemented demonstration | Benchmark of diagnosis accuracy, time, or user success against raw IPOPT and standard IDAES tools |
| A steady-state design model can be reused for HIL commissioning | SGHP model, physical PLC, MQTT integration, PID interaction, historian, and faults found | Strong feasibility case | Quantified reuse/effort baseline, reproducible test protocol, solve statistics, plant validation |
| Approximate dynamics are sufficient for some commissioning tasks | Recycle tearing, retained state, smoothing filters, stable PLC interaction | Prototype evidence | Identified parameters, comparison with plant or trusted DAE transients, error bounds, validity criteria |
| Tags and edge translation reduce industrial integration work | SGHP PLC/MQTT, lab heat-pump MQTT, geothermal OPC-UA/SCADA | Multiple feasibility examples | Common effort measures, bad-data tests, protocol comparison, schema/versioning, deployment reliability |
| The workflow is generally applicable | Components occur across several cases | Weak to moderate | A second end-to-end case unrelated to SGHP |
| The framework reduces Digital Twin development complexity | Qualitative reuse and architectural reasoning | Weak | Declared baseline, person-hours, steps, code/configuration, errors, maintenance changes |
| The model is reusable across the whole lifecycle | Design and HIL commissioning demonstrated for SGHP | Partial | Physical operation, calibration, operational application, and long-term adaptation |
| The framework improves real process performance | No direct plant outcome | Unsupported | Energy, cost, emissions, quality, reliability, or throughput outcome |
| ML enables online adaptation without extra complexity | Surrogate infrastructure and early parameter-estimation work | Prototype/concept | End-to-end evaluated hybrid or adaptive case |

## Case-study matrix

| Case | Base model | Reformulation | Reliable solving | Live integration | Physical validation | Best thesis role |
| --- | --- | --- | --- | --- | --- | --- |
| Steam-generating heat pump | Yes | Yes | Partial | Yes, HIL PLC/MQTT | Not yet | Main end-to-end case |
| Milk/three-effect evaporator | Yes | Some specification changes | Main focus | No | No | Solver reliability benchmark |
| Lab heat pump | Not yet adequate | No | No | Yes, physical MQTT data | Data exists | Physical calibration and second-case opportunity |
| Geothermal plant | Partial | No | Early issues | OPC-UA/SCADA replay | Historical industrial data | Industrial data and adaptation requirements |
| WaterTap heater | Yes, small | Yes | Diagnostic case | No | No | Cross-package reliability replication |
| Tennessee Eastman | Planned | Planned | No | No | Simulator can provide truth | Optional control/generalisation benchmark |

## Minimum viable thesis evidence

The smallest experimental programme that would make the proposed structure defensible is:

### 1. Canonical-variable and reformulation benchmark

Test the method on several unit types and at least one multi-unit recycle flowsheet.

Record:

- valid replacements accepted;
- invalid replacements rejected;
- degrees of freedom before and after;
- structural singularities detected;
- initialisation and solve success;
- IPOPT iterations and wall time;
- number of user operations or code statements compared with direct Pyomo/IDAES fixing.

This turns an implemented abstraction into evaluated research.

### 2. Repeated-solution reliability benchmark

Use the evaporator family and one independent model.

Compare:

- cold solve;
- standard IDAES initialisation;
- previous-state restoration;
- warm-start options;
- fixed-step continuation;
- adaptive homotopy, if implemented.

Vary perturbation magnitude and direction. Repeat timings and report software versions, solver versions, hardware, raw logs, and failure criteria.

### 3. SGHP HIL evaluation

Define a fixed commissioning test suite rather than relying on narrative observations.

Include:

- changes in pump speed and valve position;
- PID setpoint changes;
- expected alarms and interlocks;
- deliberately incorrect PLC logic;
- out-of-range and infeasible process conditions;
- communication interruption and stale values;
- startup assumptions and minimum-flow safeguards.

Report solve success, latency, deadline misses, settling time, overshoot, steady-state error, and faults detected.

### 4. Reuse and effort accounting

Reconstruct the design-to-HIL change as an explicit artifact inventory.

Count:

- process equations and unit models retained;
- components added or modified;
- variable replacements;
- tags and unit mappings;
- transfer-function parameters;
- lines of case-specific integration code;
- reusable platform or Ahuora-Live code;
- person-hours for each stage, using repository history or a documented retrospective where necessary.

Compare against one credible baseline, preferably a purpose-built Python/IDAES HIL implementation or the estimated steps required in the original workflow. Do not use lines of code as the only measure.

### 5. Dynamic approximation validation

After the physical SGHP is available, perform step tests and estimate relevant time constants and delays. Compare measured responses with:

- the pseudo-dynamic repeated steady-state model;
- a simple identified transfer-function baseline;
- a full dynamic model if one is available.

Report prediction error and identify which commissioning tests are valid despite approximation error.

If SGHP plant data will not be available in time, use the lab heat pump or a trusted dynamic simulator for this comparison and narrow the SGHP claims accordingly.

### 6. Cross-case synthesis

Apply at least the tagging/model-runner or reformulation workflow to one additional process. The lab heat pump is useful if physical validation is the priority. Geothermal is useful if industrial data, OPC-UA, and missing-information handling are the priority. A small but complete second case is more valuable for thesis generality than beginning several additional partial cases.

## High-value optional evidence

### Lab heat-pump hybrid model

The lab case could turn the currently unsupported ML/adaptation claim into evidence. Compare a calibrated first-principles model, a pure data-driven model, and a hybrid or residual model on held-out operating conditions. Include energy-balance closure, COP prediction, uncertainty, and extrapolation.

### Geothermal soft sensor or parameter estimation

Build one bounded application, such as turbine-power prediction, heat-exchanger fouling estimation, or brine-outlet-temperature prediction. Compare first-principles, ML, and hybrid approaches using time-blocked validation. Write the result back to the SCADA environment as a soft sensor.

### Diagnostic user study

A small controlled task could compare raw IPOPT output, IDAES Diagnostics Toolbox output, and Ahuora's process-aware explanation. Even a modest study with process-modelling users would substantially strengthen the diagnostics contribution.

### TEP control benchmark

TEP would be useful for dynamics, disturbances, and MPC, but it is not necessary for the minimum coherent thesis. It should only be prioritised if control remains a research question and there is time for a complete benchmark.

## Claims that require wording changes now

| Current style of claim | Safer current wording |
| --- | --- |
| "Significantly reduces duplication of effort" | "Demonstrates reuse of the process model and integration components; the reduction in effort is evaluated using..." |
| "Minimal changes" | "A bounded set of model reformulation, state, and integration changes" |
| "Lifecycle-complete" | "Toward lifecycle reuse" or "design-to-commissioning reuse" |
| "Similar enough to the real system" | "Produced behaviour sufficient to exercise the PLC in HIL tests"; reserve plant similarity for measured validation |
| "Generic" | "Not heat-pump-specific by construction and demonstrated in one end-to-end case" |
| "Live data is solved" | "Transport and basic tag mapping are implemented; quality, timing, calibration, and deployment remain open" |
| "Reduces complexity" | "Reduces specified forms of user-visible model and integration work" |
| "Improves real-world performance" | Do not claim until a physical outcome is measured |

## Priority order

### Priority 1: Freeze the thesis question and evidence measures

Choose the main question and contribution list in [[phd.proposed-thesis-structure]]. Define the exact metrics before adding more platform features.

### Priority 2: Turn existing results into reproducible benchmarks

The warm-state experiment, variable replacement, and SGHP HIL work already contain the core contributions. Reproducibility, baselines, and quantified outcomes offer more thesis value than opening another technical strand.

### Priority 3: Complete the SGHP paper conservatively

The paper should lead with design-to-HIL reuse. Add a workflow-effort table and commissioning test results. Remove or qualify claims about the physical system, full lifecycle, genericity, and significant effort reduction until supported.

### Priority 4: Add one second end-to-end or validation case

Prefer the lab heat pump if plant-model validation is feasible. Prefer geothermal if a useful calibrated soft sensor can be completed. Avoid splitting effort across both unless one is already near completion.

### Priority 5: Write synthesis while experiments run

Draft Chapters 1-4 now. The literature and method chapters can be stabilised before final case results. Keep an evidence ledger linking each thesis claim to a figure, table, test, dataset, repository version, and chapter.

### Priority 6: Defer side strands

Defer RBONs, broad hierarchical modelling, P&ID automation, generic online ML, and additional UI or dashboard work unless they directly unblock an experiment in the proposed structure.

## Suggested evidence ledger format

Use one row per claim or result:

| ID | Claim | Artifact/version | Case/data | Baseline | Metric | Result | Limitation | Thesis location |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | Prior state reduces repeated-solve cost | Commit and environment | Evaporator sweep | Standard initialisation | Success, iterations, time | To be regenerated | Single process | Chapter 5 |
| E2 | Variable replacement preserves valid model specification | `pyomo-replace` release | Unit and flowsheet suite | Direct fix/unfix | Detection and solve success | To be measured | EO models only | Chapter 4 |
| E3 | Design model can drive PLC HIL | SGHP model and PLC project | Commissioning test suite | Purpose-built baseline | Reuse, effort, latency, test pass rate | To be measured | Pseudo-dynamic | Chapter 7 |

## Decision rule for future work

Before starting a new technical task, ask:

1. Which research question does it answer?
2. Which thesis claim will it support or falsify?
3. What baseline and metric will make the result evidence rather than a demonstration?
4. Does an existing case already provide a cheaper route to that evidence?
5. What work will be dropped to make room for it?

If these questions do not have concrete answers, the task is likely platform development or exploratory research rather than necessary thesis work.
