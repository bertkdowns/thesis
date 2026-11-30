---
id: ok973cjw276dwplue9v8ac7
title: Escape37 Abstract
desc: ''
updated: 1790637858423
created: 1790565644276
---

# Agent Friendly Automatic Model Reformulation of a Steam Generating Heat Pump 

Digital twins are typically developed for a single purpose, even though their value increases when the same underlying model can support a variety of tasks, including model predictive control, real-time parameter estimation, retrofit assessment, and other higher-level analyses. Using a steam-generating heat pump as a case study, this paper asks what  can remain unchanged when a process digital twin is adapted to a new purpose, and what must be reformulated. By starting with a steady-state model of the Steam-Generating Heat Pump, we document and discuss the changes required for it to be used across four applications: hardware-in-the-loop PLC testing, real-time state estimation, model predictive control, and integration into a larger energy system.. This is done using Agent-assisted model development for Hardware-in-the-loop PLC testing, a real-time state estimation model, a real-time Model Predictive Control Application, and an integration study where the model is used as a small piece of a larger project. 
We use these findings to propose a modelling framework in which a validated process model can be reformulated through explicit transformations that change its fidelity, scale, system boundary, and inputs and outputs. These transformations allow task-specific models to be derived without rebuilding the process model for each application, so it is easy to keep track of what new information and assumptions are added. They also give an AI agent a defined set of operations for configuring models, running tests, and analysing results. The framework is used to recreate the models used for each use case on the Steam Generating Heat Pump. We show that by preserving a traceable connection to the validated model and documenting the assumptions behind each transformation, less validation is needed to be confident the adjustments proposed by the AI agent are sensible, while retaining the flexibility required of a multipurpose digital twin. The result is a practical method for assessing and implementing multipurpose process digital twins, grounded in several applications of the same physical plant.
 