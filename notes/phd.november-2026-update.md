---
id: ecb5zadonr7sipcrlmlp7c8
title: November 2026 Update
desc: ''
updated: 1796001660642
created: 1795999739784
---

Hmm, things have been busy.

AI is definitely moving fast and that changes how things are done a lot. It's really hard to come up with something novel, or in other words the answer to the question "How do I build a Digital Twin better and faster?" is "Just use AI". In many ways, the idea of a digital twin is standard enough that you can take drawings, data, and even database connections to a plant and give it to an AI and the AI agent can use that with our Ahuora MCP connectors to build an entire model of your plant very quickly, and even setup the data integration to and from the model to run it in a real time system. An example of this is https://github.com/bertkdowns/heat-pump-visualisation , which I made with claude in pretty much just a single prompt, and it works good enough.

Admittedly, one of the things that is helpful with that specific example is that I had already setup influxdb to make everything accessible, and done all the groundwork with setting up tags etc. And it's not a true digital twin, it's just a data visualisation platform. However, it does use simple models to estimate the heat duty across the heat exchangers. I could add credentials for homeassistant to enable actuation easily enough. I think we could turn it to a full digital twin without too much more work.

However, one good thing is that as prototypes are now cheap, testing out an idea that I have is much easier to do. I think the main goal is to find something that I can do differently, creating whole new problem definitions etc that I can explore. 

One such idea is the multifidelity workspace idea - I think we can take that a lot further to build some very big models that are solvable in some level. Going bigger is definitely something new - just like google maps models the world in road data, could we model the entire world in terms of factory effiientncy, electricity use, power use, mass and energy in and out etc? couldn't we do it at every scale from 1D dynamic heat exchangers to multi-decade economic global booms and busts? Could we make the World Wide Web for digital twin models? What will that een look like?

The other main idea is how do we track everything that is going on? How can we leave a breadcrumb trail that is understandable by both human and machine, that the ai solved a problem by taking data from here, going through these processing steps, and extracting these meaningful results, which is then fed into this system, which is then used in this visualisation/actuation? And once it's been done once by the AI, how can we ensure that it's going to be done exactly the same way every single time? The easy way to do this is to just get the AI to write a piece of code to do what it did, but also we should be able to measure and veritfy and validate the code too. I'm not sure exactly what is going to be the best way to do that. I find cloudflare's way of doing things to be quite interesting, with durable objects and agents writing scripts intended to be executed again and again but also sandboxes etc to keep things safer. I think that something similar will have to be adopted by everyone else too. To me, I kinda want to build something related to that with webassembly - you can do a lot using webassembly I think. We could define modules with specified inputs and outputs, and the ai makes the modules, writes the code, decides what the module needs to use by way of external services (the webassembly component interface). And then we can just validate that we are happy with the things a module uses in terms of external services. We have moved up from the implementati0on layer to the permissions. 


A big related idea we have been talking about is how we can actually get AI to do the whole consulting workflow. It sounds like our main idea is to have ways that we can safely pass/connect various data sources together so that the AI can do a bunch of stuff with the data sources of different formats. That seems very related to tracking everything that is going on and making pipelines. If we can say 'this pinch analysis case study has  been directly generated from the model we just made of your plant', it will help a lot, because then the user can mostly focus on validating the model of the plant and no have to worry abou the heat pump. 

. 


