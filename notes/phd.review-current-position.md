---
id: phdreviewcurrentposition
title: Review of Current Thesis Position
desc: A critical synthesis of the thesis plans, completed work, and defensible contribution as of July 2026.
updated: 1784947478307
created: 1784947478307
---

# Review of Current Thesis Position

This note reviews the plans and work recorded in the thesis notes and related project repositories. It distinguishes the original ambitions from the contribution that the current evidence can support.

See also [[phd.proposed-thesis-structure]] and [[phd.evidence-and-next-work]].

## Executive conclusion

There is enough work for a coherent thesis, but the coherence does not come from including every Digital Twin topic explored so far. The strongest thesis is about a **software-supported workflow for constructing a dependable equation-oriented process model and reusing it for more than one Digital Twin application**.

The current work supports a contribution chain of:

1. Define a reusable steady-state process model with an explicit, safe specification interface.
2. Make the model more dependable under reformulation and repeated solution.
3. Repurpose the model for a different calculation task without rebuilding it.
4. Add approximate state and dynamics where a full DAE model is not justified.
5. Connect the repurposed model to PLC, SCADA, and historian systems through tags and standard messaging.
6. Evaluate the workflow through the steam-generating heat-pump case and narrower supporting cases.

The Ahuora Digital Twin Platform is the research instrument and implementation of this workflow. The thesis should not rely on the claim that the entire Ahuora product, every platform feature, or every explored modelling technique is itself one unified research contribution.

## How the research framing has evolved

### Original proposal

The proposal asks: *How effectively can a software framework reduce the complexity of implementing new Process Digital Twins?* It distinguishes essential modelling complexity from accidental complexity in data integration, deployment, adaptation, and applications, and proposes evaluating architecture through theory, implementation, and case studies. See [[proposal.proposal]].

This is a useful motivation, but it is broader than the work evaluated so far. In particular, the original formulation encompasses heterogeneous data, machine learning, supervisory control, and design optimisation. It also proposes a comparison with conventional implementations. That comparison has not yet been completed.

### Architectural-properties phase

The cohesiveness plan reframes the thesis around the consequences of Ahuora's design properties, asking how each property affects Digital Twin development. See [[phd.cohesiveness]] and [[phd.potential-characteristics]].

This is a promising analytical method, but the list of possible properties is too broad for a thesis argument. Statelessness, idempotence, FMUs, versioning, multi-fidelity modelling, surrogates, testability, dynamics, and virtualisation do not yet have equal implementation or evidence. They should not all become thesis chapters.

### Four-question phase

The later plan identifies questions concerning abstraction, operator networks, real-world value, and maintainable software. It explicitly recognises that the operator-network work is a side tangent and that suitable measures of benefit remain unresolved. See [[phd.plan]].

These questions are related by the Digital Twin setting, but they are not one cumulative argument. Operator networks could become a separate paper, but do not currently appear necessary to explain or validate the strongest completed work.

### Current bottleneck-driven phase

The February 2026 update narrows the practical questions to reliable solving and connection to live data. See [[phd.2026-february-update]]. The subsequent workflow note describes a base steady-state model, adaptation to dynamics or optimisation, and integration with live systems. See [[digital-twins.process-to-build]]. The heat-pump paper then implements much of this narrower workflow. See [[phd.rapid-digital-twins]].

This is the most coherent current direction because its parts depend on one another. A model cannot be reused online unless it can be reformulated, solved repeatedly, given state, and connected to external systems.

## Recommended central argument

The current work is best organised around this argument:

> Process Digital Twins are often expensive because models and integrations are built for individual applications. A reusable equation-oriented base model, combined with explicit specification management, dependable repeated solution, application-specific reformulation, and tagged industrial interfaces, can reduce the duplicated work needed to move from process design models to commissioning and live applications.

This is narrower than claiming to automate the construction of a complete Digital Twin from scratch. It is also stronger because each part can be tied to an implemented artifact or case study.

## Candidate research question

> How can a software-supported modelling workflow reduce the effort and duplication required to construct, reformulate, and reuse equation-oriented process models for Digital Twin applications?

Candidate subquestions are:

1. Which model abstractions allow an equation-oriented process model to be safely respecified for different applications while preserving a square and structurally valid system?
2. Which state reuse, continuation, and diagnostic techniques improve reliability when such models are modified or solved repeatedly?
3. How can a steady-state design model be adapted for real-time or hardware-in-the-loop use without constructing an entirely separate dynamic model and integration stack?
4. What do the case studies show about the effort saved, limits of reuse, and conditions under which the workflow generalises?

The phrase "reduce effort and duplication" is preferable to "eliminate the majority of accidental complexity" unless a much broader comparative evaluation is completed.

## Defensible contributions so far

### A reusable Digital Twin construction and adaptation workflow

The notes now contain a recognisable sequence from source information, to model building blocks, to a steady-state base model, to application-specific adaptation and live integration. See [[digital-twins.process-to-build]]. The heat-pump work makes the latter stages concrete through variable replacement, pseudo-dynamics, tags, MQTT, a physical PLC, and a historian. See [[phd.rapid-digital-twins]].

The contribution is not simply "a platform exists." It is the explicit workflow, the responsibilities assigned to each stage, and evidence about where reuse succeeds or fails.

### Canonical variables and safe model reformulation

The degrees-of-freedom work proposes a model interface in which canonical specifications define a square base model and alternative specifications replace them one-for-one. Structural checks detect invalid replacements. See [[phd.paper-ideas]]. This is implemented in the `pyomo-replace` project and integrated into Ahuora.

This can support a methodological contribution if evaluated across multiple units and flowsheets. It is especially valuable because it connects model usability, structural validity, initialisation, and reuse for different tasks.

### Dependable repeated solution

The previous-state experiment is the strongest quantitative result in the notes. In the recorded evaporator test, prior solved states typically required 3-5 IPOPT iterations, while conventional initialisation required 34-140 iterations; the temperature-specified conventional cases were reported infeasible while the prior-state cases solved. See [[ahuora.initialisation-storing-previous-model-state]].

This supports a focused claim that interactive and online modelling should treat the previous successful model state as a first-class artifact. The result still needs replication across models, perturbation sizes, and repeated runs before being generalised.

The three-effect evaporator also supplies evidence that direct solution failure does not imply infeasibility: a 1 kg/s change failed while a sequence of 0.1 kg/s changes reached the same point. See [[phd.2026-february-update]]. This motivates continuation or homotopy as part of the workflow.

### Application-specific model reuse

The steam-generating heat-pump model was reformulated from a design-oriented steady-state model into a virtual plant for PLC testing. The workflow includes replacing model specifications, tearing selected stream equalities, retaining state between solves, applying first-order smoothing, and mapping model properties to industrial tags. See [[case-studies.steam-generating-heat-pump]] and [[phd.rapid-digital-twins]].

This demonstrates feasibility of design-to-commissioning reuse. It does not yet establish whole-lifecycle reuse because physical operation, calibration against plant data, soft sensing, real-time optimisation, and operational control have not been demonstrated.

### Reusable industrial integration

The heat-pump case implements bidirectional MQTT communication with a physical Unitronics PLC and stores results through Telegraf in a time-series database. The lab heat-pump work independently shows MQTT unifying reverse-engineered Modbus and power-logger data. See [[case-studies.lab-heat-pump]]. The geothermal work provides an additional OPC-UA and SCADA context, although its process model remains incomplete. See [[geothermal.platform]] and [[geothermal.scada]].

Together, these cases support a practical architectural claim: translate protocols at the edge, use semantic process tags at the model boundary, and keep the model independent of the source control system. They do not yet establish robust deployment under bad data, security constraints, schema changes, clock misalignment, or communication loss.

### Human-readable diagnosis of process-model failures

The heat-pump logs show raw solver failures being translated into process-specific explanations, including heat-exchanger pinch violations and liquid entering a compressor. See [[case-studies.steam-generating-heat-pump]]. The evaporator graph work explores variable-constraint structure and residual visualisation. See [[case-studies.evaporator-3-effect]].

This is a plausible supporting contribution. To become a primary contribution it needs an evaluation showing that the additional interpretation reduces debugging time or improves fault identification compared with raw solver output and the standard IDAES diagnostics.

## What should not currently be central

### Operator networks

The RBON and operator-network work is intellectually substantial but currently disconnected from the main evidence chain. It can be included as related or exploratory work, or as a paper included by publication if independently completed. It should not be required for the thesis's central argument unless it becomes the demonstrated method for adapting one of the main case-study models.

### Broad machine-learning adaptability

The proposal treats machine learning as a central adaptive layer, but the strongest current case is first-principles and pseudo-dynamic. The lab heat pump and geothermal data create a good future opportunity for parameter estimation, residual learning, or hybrid modelling. Until one of those is implemented and evaluated, ML should be presented as an extension rather than a proven contribution.

### Real-world performance benefit

There is not yet evidence of energy, cost, emissions, yield, reliability, or production improvement in a physical plant. Virtual commissioning found PLC logic problems and created a training environment, which is useful operational evidence, but it is not the same as measured process-performance improvement.

### A complete method for building Digital Twins from scratch

The source-to-model stages remain incomplete. The notes explicitly identify P&ID-to-model conversion, missing property information, and hybrid unit models as open problems. The thesis can present a reference process for the whole construction lifecycle, but should claim evaluated contributions only for the stages actually implemented.

### All Ahuora software engineering

Metadata-driven unit models, service architecture, tests, exports, and user interfaces are important enabling engineering. They belong in the implementation chapter or software artifact description. They should only be promoted to research contributions when tied to a research question and evaluated outcome.

## Main risks to the thesis argument

### The outcome measure is still unsettled

The original proposal suggests lines of code, branching, compressed size, pseudocode, and architecture diagrams. These measure user-visible structural complexity, but not necessarily person-hours, correctness, reliability, learning effort, or maintenance cost. A small, declared set of measures is needed before the final case-study evaluation.

### General claims currently rest on one end-to-end case

The steam-generating heat pump is the only case that traverses model reformulation, stateful repeated solves, industrial tags, MQTT, and HIL commissioning. The lab heat pump exercises data collection, geothermal exercises industrial data and SCADA, and the evaporators exercise numerical reliability, but they do not independently validate the whole workflow.

### "Minimal changes" is not yet quantified

The heat-pump adaptation required replacement of specifications, new relationships, stream tearing, transfer-function configuration, tags, MQTT integration, and recycle handling. This may still be much less work than rebuilding the model, but "minimal" and "significant reduction" require an explicit baseline and a record of effort.

### Pseudo-dynamics need careful positioning

Repeated steady-state solves with transfer functions are useful for virtual commissioning, but they are not equivalent to a first-principles DAE model. The thesis should define the validity domain, identify what physical behaviour is omitted, and evaluate the approximation against either plant transients or a trusted dynamic model.

### Platform and method can be confused

The thesis must separate the generalisable concepts from the Ahuora implementation. Each contribution chapter should state the principle, the implementation, the evaluation, and the limits of transfer to other equation-oriented environments.

## Overall judgement

The work is not short of technical material. Its current weakness is that ideas, platform features, prototypes, and evaluated results are mixed together. A strong thesis can be produced by centring the cumulative workflow, using the steam-generating heat pump as the end-to-end demonstration, using the evaporator work as evidence for dependable modelling, and treating the lab heat pump and geothermal work as requirements-generating or partial validation cases.

The thesis should make a modest but defensible claim: **the proposed abstractions and workflow enable useful model reuse and reduce specific forms of user-visible implementation work**. It should not yet claim that Ahuora eliminates most Digital Twin complexity, works across the whole lifecycle, or improves industrial process performance.
