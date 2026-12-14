---
id: uwd50z4zru84pndgahrfmtz
title: Multifidelity Modelling
desc: ''
updated: 1797220883082
created: 1796853944961
---


# my thoughts from a high level on the direction this is going.

![potential data pipeline from multifidelity](assets/data_pipeline.svg)

(written from the perspective of https://github.com/bertkdowns/multifidelity-equation-oriented-models/tree/61336ac14d4d30e0744663403581f1e98f2de7c6 )

I think there are a few things that this shows are really valuable:

## Separating Data from Models

In our current Ahuora Platform, a unit model is immutable, but you can add/remove things from a flowsheet. This includes setting which values you fix on the flowsheet.

When you connect a model up to real-time data sources, you suddenly have to change or overwrite all the values you are fixed. This ends up with some weird hybrid, where you are relying partially on the inital state, and partially on the parameter estimation or multi-steady-state specification. It almost reminds me of imperative vs declarative in programming. Once you do this, you can't really change any of the flowsheet's values because then you lose the specification you previously ran your multi-steady-state analysis on. There is good value in having things reproducible.

We don't really have a difference between a flowsheet and a unit model - a block allows adding constraints to build a unit model, or provides syntactic sugar for equality constraints to allow constructing a flowsheet in a very similar way. This is especially important because we allow different formulations for a block, one may simply be a few equations, and another may depend in turn on many other blocks as a subflowsheet representing the internals. Having different formulations also means fixing values on the block makes less sense, becuase what values do you fix? it depends on the formulation, and we haven't determined which formulation anything is using yet. 

The other thing that is nice about it is by default all blocks are reusable, and fully parameterised. A block can be used inside a block no problem, we don't have to make a copy of the block. if you adjust one block all blocks that use it are also adjusted the same way. if you add a new formulation to a block it's available to every other formulation that uses that block inside it. 

## Automatically matching available resources to specify the model

We provide a list of resources that the model can use. This is a list of "Known Properties" that the model could potentially fix.

These resources can have different levels of quality or accuracy. E.g high quality data may be data from sensors in the plant, that you are sure is quite precise.
Low quality data may be estimations and assumptions, e.g making an assumption that a heat pump probably runs at a COP of 3, a heat exchanger has approximately this heat coefficient or minimum deltaT, a compressor is probably 70% efficient, etc.  

This can allow for some interesting things, such as:

- Based on the list of resources, use an algorithm to automatically choose what formulation is best. (if we have lots of readings, a more detailed model may be appropriate. if we don't, choose the low-accuracy COP estimation and a simplified formulation). 
- Automatically choose what resources are fixing a model. We still strictly follow a variable replacement approach, where there are standard state variables. But resources could connect to anything. so you can write an algorithm to figure out which state variables are mathematically most closely related (look at the jacobian to see how much changing one changes the other, or look at the model network structure to see how many steps removed they are) and decide which state variables replace what. This aids to model interpretability.

## Different views - Summary view, detailed view, sheet view.

Different types of blocks look better on each. For some things, with a few equations and structs, detailed view is a really good way to see where things come from,
where they go, and what is connected. The summary view looks the most like a process flow diagram and works really well when you are relying on connections instead of constraints. 
The sheet view works really well when you are looking at a simple block/low fidelity formulation, and you can see each equation linked to a variable it calculates very clearly. 

## Discovery - Using the layers to understand where the results are coming from

It's like a stack of pancakes following the data through:

![high level data flow](https://raw.githubusercontent.com/bertkdowns/multifidelity-equation-oriented-models/61336ac14d4d30e0744663403581f1e98f2de7c6/docs/data-exchange/data-flow-overview.svg)

There are a bunch of different sources that combine together to create each layer of the data flow. These are all pretty declarative so it is easy to reproduce, and interrogate what is happening later on.

![Data Flow diagram](https://raw.githubusercontent.com/bertkdowns/multifidelity-equation-oriented-models/61336ac14d4d30e0744663403581f1e98f2de7c6/docs/data-exchange/data-flow.svg)


This is particularly good when you are connecting to a site. I am imagining that dashboards showing results, where you can click on the number in the dashboard and then see exactly where the data is coming from - which raw tags there are, which model is being used, which formulation is chosen for the block, etc.

## AI integration

This approach doesn't really do any editing of models, but it makes it very easy for ai to make models as it's just a piece of json. The declarative output and input also makes it much easier for AI to understand what is going on in a model too, as all of the information is there in JSON file. It's easy to switch out a resource layer, using the same models, and add a different set of resources, for e.g analysing historical data instead of live data. It's easy to see what the model has done. We provide good visualisation tools to see everything that an AI agent might do.



# Limitations

## The world is not a perfect hierarchy

Let's say we are modelling the a plant steam system. We can model each process as a "steam user" with an amount of steam in and condensate out. However, the process has other inputs and outputs as well. Do we model them or no? Each "Steam User" may create products which are then fed into the next "steam user". Do we model those at the higher level, or no? We kinda have to, if we want those products to go from one user to the next, as we have no ways to pass things across siblings in the hierarchy.

## We haven't discussed other use cases

How do these ideas apply to parameter estimation? Dynamics? Mean Horizon Estimation? etc.


# Literature

The most relevant piece of literature i've found is 
https://www.qrg.northwestern.edu/papers/Files/QRG_Dist_Files/QRG_1991/FalkenhainerForbus_1991_CompModeling.pdf

It talks about switching formulations for an electrical connection, e.g whether or not to model a wire as a resistor or a temperature dependent resistor or as a perfect conductor. This is very similar to what I am thinking of doing.

