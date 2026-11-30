---
id: h87upwgwdj5wvxbx0e70kwx
title: Initial Testing
desc: ''
updated: 1782791961375
created: 1782790018339
---

Created after completing https://github.com/bertkdowns/pyomo-levels/commit/4825217267dfdc028d2f25672a344024f308c84a

The initial version tried to follow the following rules:

- The "public interface" of a hierarchical block is all the variables actually directly on the block. The sub blocks are not counted at all and are considered private.
- a hierarchical block has two sub-blocks, blk.hifi and blk.lofi. Constraints are added between the variables on blk.hifi and blk.lofi.
- One of the two blocks is always deactivated. The degrees of freedom should be the same with either one activated. 


We need to figure out the architecture a lot more. It doesn't really work very well like this, because:

-  trying to build a model from other unit operations is pretty weird - you have a bunch of arcs etc in the hifi model. 
- ports don't show on the public interface. You'd have to recreate the public interface with ports there, and then add the constraints that they are also on the private hifi models too. It feels kinda weird.
- there is a lot of boilerplate code linking everything up.
- initialisation is a pain. Sequential decomposition doesn't work very well with hierarchical models (you really only want sequential decomposition on the highest level, which calls initialisation on the sub-model, which then runs sequential decomposition on the sub-model).


Some options:

Follow more of idaes's style process blocks with build methods. also add an activate_hifi() and activate_lowfi() method. That might allow us to cut out some of the boilerplate and reuse the same structures more by using custom logic. Would also keep things a little more modular.

Other annoyances:

- Because we are using pure idaes, fixing other variables/expressions is much more of a hassle than it is in the platform, because the ports etc don't have all the properties.


Right now I'm really wanting to rewrite pyomo with a framework that has stricter rules and is more conducive to this type of modelling.


