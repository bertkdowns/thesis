---
id: el835axlnczgiowym84s7bh
title: Environment
desc: ''
updated: 1782863044356
created: 1782792311489
---


I think that the environment you run AI in makes a really big difference. It needs to have access to the right tools and information sources to be effective.

It can often get the wrong idea and do something completely different to what you wanted it to do. This is most commonly a problem when you have specified one thing clearly that it gets focused on at the expense of other important factors. 

It seems to do pretty good at developing new features when you have a good specification for what you want. It is much harder when you don't know exactly what you want.

If you want a lot out of an AI, you need to give it a pretty big task. giving good test cases makes the output so much better.

One problem with our current setup is that even the playwright tests test implementation details - e.g how the user interface works etc. We should be testing "can you solve this model?" more generally. I kind of like the idea of an AI architecture where the AI builds stuff for itself, e.g the AI builds a simulation platform, checks if it is working well by building a flowsheet in it, and then continues.