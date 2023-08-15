* Make the world bigger, area lvl1-9

* add enemies lvl1-9 (9 is dragon, 1 is rat )

* Drop items/abilities to use lvl1-9

* => Implement Items & Abilities
* => Implement enemies

=> Start lvl1 enemies & how to kill them , then add enemies which counter you, etc.

=> Add first lvl enemies and give player abilities to use against them
=> Add a variation and also from other side


Also: I want to visualize area-lvl/grid/spawn groups => map editor add configuration GUI (give also to end users)
=> GUI also for changing enemies/items/etc.

& save in edn files.

=> Tooling for World => Creatures => Items, Abilities => Effects & Modifiers => You need an overview over all existing connections of components/effects/modifiers/etc. and data structures,etc. 

=> Plan/design the tools first then look at your existing code. Don't get lost in the code too much.

=> First an overview:

* I want to see everything which is going on at the moment in the proper detail-level and nicely organised.

=> What is going on in each function/variable/namespace? => Summarize/Document it (treeview) in your own words, can keep short.

E.g.

# Components: 
* body.rotation-angle: after 'moved', sets image-rotation to movement direction angle degrees.

I want to know:
* What is all there in this game/architecture/data,etc.

And how should this overview look like , design wise, diagrams, text, wiki etc.??

Actually I want to have an overview over the 'data'!

What data is there for example main-screen?

Before main screen => window-config, screens.

I dont know how this should look...