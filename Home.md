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

***

Okay, so where do we start from?

The relevant files for the condition graph are `pokenav_conditions.c` and `menu_specialized.c`, so go take a look at them.

Hopefully most of the function names in that first file are quite self-explanatory. You may have noticed one called `GetMonConditionGraphData` deep in the file.

Let's take a look at it:

         menu->graph.conditions[loadId][CONDITION_COOL] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_COOL, NULL);
         menu->graph.conditions[loadId][CONDITION_TOUGH] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_TOUGH, NULL);
         menu->graph.conditions[loadId][CONDITION_SMART] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SMART, NULL);
         menu->graph.conditions[loadId][CONDITION_CUTE] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_CUTE, NULL);
         menu->graph.conditions[loadId][CONDITION_BEAUTY] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_BEAUTY, NULL);

You guessed it: this function reads each Pokémon's contest data. We can change what type of data it reads by changing the `MON_DATA` portion.

Let's say we want to display Effort Values on the graph. It's as easy as replacing the `COOL`, `TOUGH`... part of the variable with `ATTACK_EV`, `DEFENSE_EV`...

So the chunk of code will look like this:

         menu->graph.conditions[loadId][CONDITION_COOL] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_HP_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_TOUGH] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPATK_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_SMART] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPDEF_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_CUTE] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_DEF_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_BEAUTY] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_ATK_EV, NULL);

Because we're working with a pentagon, there's only five stats we can display for now. I left out `Speed` in this case.

***

Let's go to that second file now:

         graph->conditions[id][CONDITION_COOL] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_COOL, NULL);
         graph->conditions[id][CONDITION_TOUGH] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_TOUGH, NULL);
         graph->conditions[id][CONDITION_SMART] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SMART, NULL);
         graph->conditions[id][CONDITION_CUTE] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_CUTE, NULL);
         graph->conditions[id][CONDITION_BEAUTY] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_BEAUTY, NULL);

Hey, this looks familiar...

Yup, the function `GetConditionMenuMonConditions` does... the same as the other one. As far as I'm concerned, at least.

No problem though, just modify the same portion, and we're golden! You can even try running `make` and see the progress for yourself.

Now to the meat of the matter: **_let's make a hexagon_**!

***

Okay, first we have to add the _**constant**_ for the stat that we couldn't display earlier.

We do this by declaring it in the `enum` that handles mon conditions. Let's go to `include/menu_specialized.h`.

        enum {
            CONDITION_COOL,
            CONDITION_TOUGH,
            CONDITION_SMART,
            CONDITION_CUTE,
            CONDITION_BEAUTY,
            CONDITION_COUNT
        };

        enum {
            GRAPH_COOL,
            GRAPH_BEAUTY,
            GRAPH_CUTE,
            GRAPH_SMART,
            GRAPH_TOUGH,
        };

There are two of them here. 

You may notice that they are in a different order: they both start from the top of the graph, but the first goes counter-clockwise, while the latter is clockwise.

Here's an image of the graph so you get the idea:

![graph](https://github.com/marlux895/pokeemeraldtest/assets/141656905/a4df9d9c-f36c-4780-bdba-028b182d43e1)

From this to an hexagon...

The most sensible thing to do would be adding a point at the `bottom` of the graph, between the `smart` and `cute` points.

So, we're going to add the extra constant between smart and cute:

```diff
        enum {
            CONDITION_COOL,
            CONDITION_TOUGH,
            CONDITION_SMART,
+           CONDITION_EXTRA,
            CONDITION_CUTE,
            CONDITION_BEAUTY,
            CONDITION_COUNT
        };

        enum {
            GRAPH_COOL,
            GRAPH_BEAUTY,
            GRAPH_CUTE,
+           GRAPH_EXTRA,
            GRAPH_SMART,
            GRAPH_TOUGH,
        };
```

We could change the names of the constants, but it's _**really**_ tedious to do manually, so let's just go with this.

***

Okay, remember those things we changed in `pokenav_conditions.c` and `menu_specialized.c`?

Let's go back to them; we'll add the lines for the `extra` condition. Just use the existing ones as reference:

```diff
         menu->graph.conditions[loadId][CONDITION_COOL] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_HP_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_TOUGH] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPATK_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_SMART] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPDEF_EV, NULL);
+        menu->graph.conditions[loadId][CONDITION_EXTRA] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPEED_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_CUTE] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_DEF_EV, NULL);
         menu->graph.conditions[loadId][CONDITION_BEAUTY] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_ATK_EV, NULL); 

         graph->conditions[id][CONDITION_COOL] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_HP_EV, NULL);
         graph->conditions[id][CONDITION_TOUGH] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPATK_EV, NULL);
         graph->conditions[id][CONDITION_SMART] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPDEF_EV, NULL);
+        graph->conditions[id][CONDITION_EXTRA] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_SPEED_EV, NULL);
         graph->conditions[id][CONDITION_CUTE] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_DEF_EV, NULL);
         graph->conditions[id][CONDITION_BEAUTY] = GetBoxOrPartyMonData(boxId, monId, MON_DATA_ATK_EV, NULL);
```

Now that we've declared all _**six**_ points of the hexagon, we need to draw the _**lines**_ that connect them. The _**sides**_, if you will.

***

Here, in `menu_specialized.c`, we can find the functions that calculate each line of the graph.

They're called `ConditionGraph_CalcRightHalf` and `ConditionGraph_CalcLeftHalf`, and they calculate the lines of each half of the graph.

Inside them, we'll find the function we are looking for: **`ConditionGraph_CalcLine`**. We want to change some of their parameters. 

Each instance of the function includes a small comment explaining which line it calculates. Really useful!

In `ConditionGraph_CalcRightHalf`, the line from cute to smart is calculated. Since it's a pentagon, this line crosses the center line, so the function needs to include part of the left half. 

This takes the form of `graph->scanlineLeft[0]` as the last parameter of the `CalcLine` function:

         ConditionGraph_CalcLine(graph, graph->scanlineRight[0], 
         &graph->curPositions[GRAPH_CUTE], &graph->curPositions[GRAPH_SPEED], i, graph->scanlineLeft[0]);

$${\color{lightgreen}     ↑↑↑ }$$

Let's modify this function to make a line from `cute` to `extra`.

***

Now... you'd think that, by making this an hexagon, this line wouldn't cross the center anymore.

And you'd be right, but we still need to keep that `scanlineLeft` parameter. If we don't, the whole thing _**will**_ go crazy, you can try it!

With that in mind, it's just a matter of changing the `GRAPH_SMART` to `GRAPH_EXTRA` everywhere after the comment.

***

We still only have 5 sides coded in, though.

Let's go to the left side of the graph, `ConditionGraph_CalcLeftHalf`.

Here, there's only `two` sides that are calculated, since the bottom line of the pentagon is calculated in the right half.

To code this last line, we're going to try and understand some of the parameters in the `CalcLine` function. Specifically that `dir` boolean.

***

See, by looking at the code we modified just earlier, we may notice a little variable called `i`:

```diff
        // Calculate Cute -> Speed line
~~~>    i = (graph->curPositions[GRAPH_CUTE].y <= graph->curPositions[GRAPH_SPEED].y);

        ConditionGraph_CalcLine(graph, graph->scanlineRight[0], &graph->curPositions[GRAPH_CUTE], &graph->curPositions[GRAPH_SPEED], i, graph->scanlineLeft[0]);
```