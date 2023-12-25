# Adding a graph that displays Pokémon stats

Think of the Super Training menu in XY, or the stats screen in SV: **a graph to display your Pokémon's stats, in a non-intrusive way.**

Cool stuff, right? Turns out it's easier than it sounds to make. **_Let's go!_**

***

You probably know about contests in these games, right? There's these different categories, and whatnot.

You may also recall there being a **graph**. One that displays the contests stats of each mon. _This makes our work much easier!_ 

Still not trivial, mind you. There is a total of `five` contest stats, so the graph takes the form of a `pentagon`.

Conversely, the amount of stats relevant for Pokémon battling is `six`, so we should be using an `hexagon` to display all of them nicely.

For now though, let's stick to that pentagon and build up from there.

***

Note that, following this tutorial, **you won't be able to see contest stats anymore**. We'll be changing the function of the original graph, after all.

Also, **the Pokéblock feeding screen will break**. If you value contests enough for them to be in your project, then I can only advise against using my method. 