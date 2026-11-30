---
id: phdproposedthesisstructure
title: Proposed Thesis Structure
desc: A chapter structure built around dependable and reusable equation-oriented Process Digital Twins.
updated: 1784947478307
created: 1784947478307
---

# Proposed Thesis Structure

This structure is based on the review in [[phd.review-current-position]]. It is designed to make the completed work cumulative rather than presenting Ahuora as a catalogue of features.

## Working title

**Dependable and Reusable Equation-Oriented Models for Rapid Process Digital Twin Development**

Alternatives:

- **From Process Model to Digital Twin: A Workflow for Reliable Model Reuse and Industrial Integration**
- **Reducing Duplication in Process Digital Twin Development through Model Reformulation and Reuse**
- **A Software-Supported Workflow for Reusable Process Digital Twins**

The first title gives reliability and model reuse equal weight. The second is more readable and application-oriented. "Lifecycle-complete" should be avoided unless operational use is demonstrated before submission.

## Thesis statement

> A Process Digital Twin can be developed with less duplicated, application-specific work when it is based on a reusable equation-oriented process model with explicit specification management, dependable stateful solution, application-specific reformulation, and standard tagged interfaces to industrial systems.

## Research questions

### Main question

> How can a software-supported modelling workflow reduce the effort and duplication required to construct, reformulate, and reuse equation-oriented process models for Digital Twin applications?

### RQ1: Model specification and reformulation

> Which abstractions allow an equation-oriented process model to be safely respecified for different applications while preserving a square and structurally valid system?

This is answered through canonical variables, one-for-one variable replacement, degrees-of-freedom management, structural checks, and replacement-aware initialisation.

### RQ2: Dependable repeated solution

> Which state reuse, continuation, and diagnostic techniques improve reliability when process models are incrementally modified or solved repeatedly?

This is answered through persisted solved state, warm starts, staged initialisation, continuation or homotopy, and interpretable diagnostics. The evaporator family is the primary evaluation context.

### RQ3: Reuse for live and commissioning applications

> How can a steady-state process model be adapted for real-time or hardware-in-the-loop use without constructing a separate model and integration stack from scratch?

This is answered through reformulation, approximate state and dynamics, semantic tags, Ahuora-Live, MQTT, and the steam-generating heat-pump HIL case.

### RQ4: Benefits and limits

> To what extent does the workflow reduce user-visible implementation work, and under what conditions does model reuse remain valid?

This is answered through explicit effort and complexity measures, cross-case comparison, dynamic accuracy, solve reliability, and a discussion of limitations.

## Proposed contributions

### C1: A reference workflow for reusable Process Digital Twins

A staged workflow connecting base-model construction, safe specification, dependable solution, application-specific reformulation, approximate or full dynamics, semantic tagging, and industrial integration.

### C2: A canonical-variable method for safe equation-oriented model reformulation

An explicit base specification, one-for-one variable replacement, structural validation, and replacement-aware initialisation that permit one process model to be used for different calculation tasks.

### C3: A dependable repeated-solution strategy

A strategy combining persistence of previous successful states, staged initialisation, continuation, and process-aware diagnostics for interactive, multi-steady-state, and online model execution.

### C4: A method for adapting steady-state models to HIL applications

A practical approach based on selected stream separation, retained state, first-order or first-order-plus-delay transfer functions, tagged I/O, and a reusable message-based execution service.

### C5: Empirical lessons from complementary process cases

Evidence about where the workflow saves work, where it fails, what remains process-specific, and which requirements emerge from real control, data, and numerical environments.

## Chapter outline

## 1. Introduction

### Purpose

Establish the practical problem: Process Digital Twins are often purpose-built, and the cost of rebuilding process representations and integration logic limits adoption and lifecycle reuse.

### Content

- Process-industry motivation.
- Distinction between essential process-modelling complexity and user-visible accidental complexity.
- Problem of single-application models and duplicated implementation.
- Scope: equation-oriented process models, design-to-commissioning/live reuse, and software-supported workflows.
- Research questions and contributions.
- Research method and thesis roadmap.

### Important boundary

Do not promise automatic P&ID conversion, universal machine learning, complete process control, or measured industrial optimisation unless these are completed later.

## 2. Background and Research Gap

### Purpose

Show why existing Digital Twin reference architectures, process simulators, and industrial communication tools do not by themselves provide the complete workflow being studied.

### Content

- Process Digital Twin definitions and the distinction among model, Digital Shadow, virtual plant, virtual commissioning model, and operational Digital Twin.
- Digital Twin lifecycle and model reuse.
- Equation-oriented modelling, degrees of freedom, structural singularity, and initialisation.
- Steady-state, pseudo-dynamic, and DAE approaches.
- Industrial integration: PLC, SCADA, OPC-UA, MQTT, historians, semantic tags, and edge translation.
- Existing commercial reuse workflows in Aspen HYSYS, gPROMS, Simulink/Modelica, and relevant academic work.
- Software abstractions and information hiding as applied to modelling workflows.
- Research gap: limited systematic evidence about moving a reusable process model between applications while preserving solvability and minimising case-specific integration.

### Material to reuse

Use [[proposal.review]], [[lit-review.questions]], [[digital-twins]], [[digital-twins.better-twins-faster]], and the background in [[phd.rapid-digital-twins]]. The literature review should be restructured around the research questions, not reproduced as a broad catalogue.

## 3. Research Method and Evaluation Framework

### Purpose

Explain how platform design and case-study evidence answer the research questions.

### Content

- Design-science or engineering-research framing.
- Ahuora as the research artifact, not the object of an uncritical product description.
- Iterative cycle: case requirement, design principle, implementation, evaluation, revision.
- Case selection and the role of each case.
- Baselines and comparison methods.
- Metrics for user-visible effort, correctness, reliability, latency, reuse, and application-specific performance.
- Threats to validity and researcher/developer bias.

### Recommended common metrics

| Dimension | Measures |
| --- | --- |
| Construction effort | Person-hours, number of steps, custom code/configuration, manual mappings |
| Reuse | Proportion of model retained, changed equations/components, duplicated logic, new case-specific artifacts |
| Structural correctness | Degrees-of-freedom errors, invalid replacements detected, structural singularities |
| Numerical reliability | Solve success rate, IPOPT iterations, wall time, perturbation size, recovery after failure |
| Online performance | Solve latency, deadline misses, message loss, stale-data behaviour |
| Model quality | Steady-state error, transient error, mass/energy balance closure, uncertainty |
| Application value | PLC faults found, commissioning tests passed, operator tasks supported, or physical performance if available |

Use a small subset consistently rather than collecting every metric for every chapter.

## 4. A Reusable Equation-Oriented Base Model

### Purpose

Answer RQ1 by defining the modelling abstraction that makes later reuse possible.

### Content

- Why a steady-state equation-oriented model is used as the base representation.
- Canonical variables as the default model specification.
- Maintaining a square system.
- One-for-one variable replacement.
- Structural validity and Dulmage-Mendelsohn analysis.
- Replacement categories for design, operation, and control contexts.
- Replacement-aware staged initialisation.
- Implementation in Pyomo/IDAES and Ahuora.

### Evaluation

- Several unit operations and at least one multi-unit flowsheet.
- Valid and deliberately invalid replacements.
- Comparison with ordinary fix/unfix workflows.
- Detection of structural problems.
- Initialisation success, iterations, and user actions.

### Existing material

Use [[phd.paper-ideas]], the `pyomo-replace` repository, and examples from the steam-generating heat-pump reformulation.

## 5. Dependable Model Construction and Repeated Solution

### Purpose

Answer RQ2 and establish that reusable models must remain solvable as specifications and operating points change.

### Content

- Why standard unit initialisation is insufficient after model-wide respecification.
- Previous successful state as a first-class part of an interactive or online twin.
- Full model-state serialisation and restoration.
- Staged initialisation after structural change.
- Continuation and homotopy after larger parametric changes.
- Scaling and bounds.
- Diagnostics translated from algebraic components to process meaning.
- Limits: invalid physical regions, zero flow, phase changes, and structural changes.

### Evaluation

- Evaporator family as the main benchmark.
- A second property package or process family to test transferability.
- Cold initialisation versus standard IDAES initialisation versus prior state versus continuation.
- Perturbation-distance sweeps.
- Repeated timing with pinned software and hardware.
- Success rate, iterations, total solves, and wall time.

### Existing material

Use [[ahuora.initialisation-storing-previous-model-state]], [[case-studies.evaporator-3-effect]], [[case-studies.milk-evaporator.effect]], [[idaes.watertap-seawater-solving-reliability]], [[idaes.diagnostics]], and [[ahuora.failed-solve-analysis]].

## 6. Repurposing Models for Live Applications

### Purpose

Answer the methodological part of RQ3 before introducing the heat-pump case.

### Content

- Determine target inputs, outputs, and sensor-like quantities.
- Reformulate the base model through variable replacement.
- Add missing application-specific equations or fidelity explicitly.
- Distinguish full dynamic models from pseudo-dynamic repeated steady-state models.
- Select breakpoints and remove stream equality constraints.
- Retain state and apply transfer functions between solves.
- Define semantic process tags and engineering units.
- Translate protocols at the edge.
- Execute through a reusable MQTT-connected model runner.
- Failure handling, stale values, timestamps, quality information, and safe fallbacks.

### Evaluation

The method chapter should state what is generic and what requires process knowledge. Dynamic approximation should be compared with a trusted transient response where possible.

### Existing material

Use [[phd.rapid-digital-twins]], [[case-studies.steam-generating-heat-pump]], [[digital-twins.data-streaming-architecture]], and [[case-studies.lab-heat-pump]].

## 7. Steam-Generating Heat-Pump Case Study

### Purpose

Provide the end-to-end demonstration and the main answer to RQ3 and RQ4.

### Content

- Process and project context.
- Original design and MSS model.
- Reused and newly added model components.
- Reformulation for virtual sensors and PLC actuator inputs.
- Approximate dynamics and recycle treatment.
- Tag mapping, MQTT architecture, physical PLC, Telegraf, and historian.
- HIL commissioning test protocol.
- PLC logic faults identified and control behaviour observed.
- Model failures at zero flow and outside the valid operating envelope.
- Comparison of reuse workflow with a declared baseline.
- Model-versus-plant results if the physical system becomes available.

### Minimum evidence needed

- A reproducible version of the model, PLC configuration, tags, and transfer functions.
- A defined set of HIL tests and pass/fail criteria.
- Solve latency and success rate.
- PID response metrics.
- A quantified account of retained versus newly written model/integration work.
- Careful wording that this validates virtual commissioning feasibility rather than operation across the whole lifecycle.

## 8. Cross-Case Evaluation and Generalisation

### Purpose

Avoid claiming generality from one end-to-end case and synthesise what the partial cases reveal.

### Cases and roles

| Case | Role in the thesis |
| --- | --- |
| Steam-generating heat pump | End-to-end design-to-HIL model reuse |
| Evaporator family | Numerical reliability, continuation, state reuse, and diagnostics |
| Lab heat pump | Real data acquisition, missing information, replay, and physical validation opportunity |
| Geothermal plant | Industrial historical data, OPC-UA/SCADA, parameter estimation, and data-quality requirements |
| WaterTap heater | Cross-property-package replication of initialisation and continuation issues |

### Content

- Which workflow stages were exercised by each case.
- Which components were reused unchanged.
- Which adaptations remained process-specific.
- Where abstraction reduced work and where it moved complexity into configuration.
- Reliability and effort results using the common metrics.
- External validity and unresolved cases.

This chapter may be folded into Chapters 5 and 7 if the non-SGHP evidence remains limited. It should remain separate only if a meaningful cross-case table and analysis can be produced.

## 9. Discussion

### Purpose

State what has actually been learned about Process Digital Twin development beyond the Ahuora implementation.

### Content

- Answers to each research question.
- General design principles and their trade-offs.
- Essential complexity that cannot be abstracted away.
- Accidental complexity reduced by the workflow.
- Complexity moved into the platform or configuration rather than eliminated.
- Limits of steady-state base models and pseudo-dynamics.
- Conditions under which model reuse is economically or technically sensible.
- Comparison with commercial simulator and Modelica-style workflows.
- Threats to validity.
- Implications for future process-modelling platforms.

### Candidate design principles

1. Preserve a valid base specification and represent alternatives as explicit transformations.
2. Treat solved state, not only model structure and parameters, as part of the reusable model artifact.
3. Separate the process model from industrial protocols through semantic tags and edge translation.
4. Add only the fidelity required by the target application.
5. Make validity limits and failed solves observable in process terms.
6. Measure reuse by what the Digital Twin builder must change, while acknowledging the complexity absorbed by the framework.

## 10. Conclusions

### Content

- Concise answers to the research questions.
- Final statement of contributions.
- Practical implications.
- Limitations.
- Focused future work: operational validation, system identification, bad-data handling, hybrid adaptation, and broader cases.

## Material placement decisions

| Existing topic | Recommended placement |
| --- | --- |
| Operator networks and RBON | Related work, appendix, or separate paper unless used in a main case |
| Generic surrogate wizard | Implementation context, not a central chapter without evaluation |
| Residual learning | Future work unless implemented in lab heat pump or geothermal case |
| Hierarchical modelling | Future work or brief discussion of fidelity selection |
| One-dimensional unit operations | Enabling implementation unless used in an evaluated case |
| Crystalliser reformulation | Separate technical paper or supporting numerical example |
| Dashboard and Excel integration | Artifact description, not a thesis contribution |
| Metadata-driven unit model generation | Implementation section or software paper |
| P&ID automation | Future work and limitation of the source-to-model workflow |
| Pinch, costing, and optimisation | Examples of model reuse; include results only if evaluated |

## Alternative structure if submitting by publication

If the thesis is article-based, a viable sequence is:

1. Integrating introduction, research questions, and evaluation framework.
2. Paper on canonical variables, replacement, and staged initialisation.
3. Paper on state persistence and dependable repeated solution.
4. Paper on rapid reuse of a design model for SGHP virtual commissioning.
5. Cross-paper synthesis, design principles, limitations, and conclusions.

A standalone Ahuora platform paper could be included before the methods papers if it contains a stable software release and an actual usability or effort evaluation. Operator-network work should only be included if publication rules permit a genuinely separate contribution and the integrating chapters explain why it matters to reusable Process Digital Twins.

## Suggested narrative in one paragraph

Process Digital Twins are commonly constructed for one application, which duplicates model and integration work and limits their wider adoption. This thesis develops a workflow in which a steady-state equation-oriented process model acts as a reusable base representation. Canonical specifications and structural checks allow the model to be reformulated safely; persisted solved states, continuation, and interpretable diagnostics improve dependable repeated solution; and selected state approximations plus semantic industrial tags allow the same model to participate in live and hardware-in-the-loop applications. The workflow is implemented in the Ahuora Digital Twin Platform and evaluated using evaporator reliability studies and a steam-generating heat-pump virtual commissioning case, with laboratory heat-pump and geothermal studies used to examine data and generalisation requirements.
