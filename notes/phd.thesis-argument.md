---
id: in8990uu5gh7pytcf2dozl2
title: Thesis Argument
desc: ''
updated: 1790815140306
created: 1790651948841
---

Digital Twins need to connect to different data sources, both online and offline, and need to be configured for a variety of cases.

We need a good way to build a model, modify a model for a variety of different use cases, and keep track of the changes, i.e keep the updated one linked to the new one. 

Three main cases are important in process models:

Steady state models are the base of many types of analysis. Design, Rating Mode, Optimisation, Economic analysis, parameter sweeps, etc. However, often different pieces of data are required for the different types of analysis.
My Variable replacement approach provides a fundamental way to reason about, change required parameters, and initialise these models. 
Additionaly, some parameter estimation techniques can be used if there are too many pieces of information required. I also introduce a method to help auto-apply parameter estimation or variable replacement based on a list of sensor tags, and just supplying a portion of the readings. 
Another thing that could help this is choosing which priors or model simplifications to use when some data is not available (e.g auto-switch to a simpler heat exchanger model when pressure drops, UA etc are not given.)



Dynamic models allow integration with real-time data, model predictive control, and many other use cases.
Real-time dynamics can be done with just breaking up the model and solving sequentially. Dynamics can also be approximated by just adding pipe latency between unit ops, we investigate how well an automatic approach to this can be used to model the steam generating heat pump, for prediction and model predictive control.
The theory builds on the variable replacement approach to support a time dimension.



Multi-level or multi-family models allow combining many different models into one. We need some sort of "Google Maps" approach where additional fidelity is layered into the model as required. We define higher-fidelity and lower-fidelity sets of equations to specify the same outputs, which can be switched between based on the available data. Potentially this can also be used to handle low flow and other degeneracies, and for multi-family models as well.


The use case of all of these are then demonstrated on the heat pump case and other industrial case studies, where many different types of analysis can automatically be performed, and it is easy to keep track of the assumptions and building blocks of the model.

The key thing is to come up with a very simple set of rules to define how this replacement, parameter estimation, time support, and model extension/simplification is done.

I propose the best way is to:

- Choose a set of state variables as your base (these are the things that you have to specify to fully specify the model by default.) These are fundamental to everything else we reason about and make everything much simpler.
- Link up the sets of equations to the state variables. The equations and variables go together. 
- Come up with specific rules for how equations are allowed to reference stuff from other equations, and consider the dependency tree.
- Build initialisation routines based on simpler and more complex approximations of the model, either by switching out sets of equations for the state variable or fixing default priors as a start.




## Substitution Hierarchy

### Level 1 — Specification substitution

Same equations, different quantities supplied.

```
Known:
    Tin, Pin, Tout

instead of:
    Tin, Pin, Q
```

E.g Variable Replacement


### Level 2 — Information substitution
The quantity isn't directly available, so infer it.

```
UA unknown
    ↓
historical measurements
    ↓
parameter estimation
```

### Level 3 — Formulation substitution

The available information cannot support the current formulation.


```
Detailed HX model
requires:
    geometry
    pressure drop parameters
    correlations

not available

        ↓

replace with:
    UA model
```

### Level 4 — Fidelity substitution

The purpose doesn't justify the computational complexity.

```
distributed dynamic model
        ↓
lumped model
        ↓
steady-state model
        ↓
surrogate
```