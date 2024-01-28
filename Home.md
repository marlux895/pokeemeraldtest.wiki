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

$${\color{lightgreen} --------------------↑↑↑ }$$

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


    // Calculate Cute -> Extra line
    i = (graph->curPositions[GRAPH_CUTE].y <= graph->curPositions[GRAPH_SPEED].y);

This inequality can be either `TRUE` or `FALSE`, so `i` defines a boolean value.

This value is used as the `dir` parameter in `CalcLine`, and it defines whether or not the line is going up or down. For reference, the `y` value starts at `0` from the top of the screen.

However, what is true in the right half of the graph becomes false in the left! 

Here's an image in hopes that you understand it, because I sure had a hard time!

![image](https://github.com/marlux895/pokeemeraldtest/assets/141656905/d9c3ba95-df16-4def-93cc-9a0a8c466baa)

This may be totally wrong for what I know, but it works for what we're going to do.

Now, we'll take the code for the `cute-extra` line and put it here in `CalcLeftHalf`, but we'll have to invert that inequality, so `TRUE` becomes `FALSE` and viceversa!

```diff
+    // Calculate Smart -> Extra line
+    i = (graph->curPositions[GRAPH_SMART].y > graph->curPositions[GRAPH_EXTRA].y);

+    ConditionGraph_CalcLine(graph, graph->scanlineLeft[0], &graph->curPositions[GRAPH_SMART], &graph->curPositions[GRAPH_EXTRA], i, NULL);
```

We don't need to add the `graph->scanlineLeft[0]` at the end here. Just put a `NULL` there.

And that's it for the line calc!

***

There's still some things to correct here, though.

If we go to the code at `//Clear after new bottom`, we can see there's this `graph->bottom` value being compared to both `smart` and `cute`.

When changing Pokémon in the graph screen, the new mon may have lower stats. So the graph needs to clear the scanlines below the bottom point of their displayed stats, down to the very bottom of the hexagon.

What was the bottom of our hexagon again? That's right, our `extra` vertex. So we're gonna replace `graph->bottom` with the current `y` value of the extra stat: `curPositions[GRAPH_EXTRA].y`.

Do this for both halves of the graph, and we're set.

***

Now for some trigonometry headaches, _**yay**_!

...or that's what I would say if it weren't **piss easy** to do!

Let's head a little down on that same file we were in. `ConditionGraph_CalcPositions` is the name.

This is the function that actually calculates the current positions of the stats in the graph.

Take a quick look inside, and you may notice a little array called `gSineTable`. It holds the values for a lot of sines (as a function of `x`), which we'll need for calculating the angle of each point from the center.

The actual values can be seen in `trig.c`. We'll neeed to see them, and study them for a bit. Let's start by understanding the `y` coordinates.

***

Let's take a perfect pentagon, resting on its side.

If we take the first vertex of its right half, its angle from the center would be of `18°`.

`sin(18°)` equals roughly `0.31`, so let's look for a value that's similar on the array.

After skimming through, you'll have seen several instances of `0.3125`, which is perfect. The values of `x` for it are `13`, `115` and `269`. Keep them in mind.

***

Now, looking again in `ConditionGraph_CalcPositions`, we'll see the equality that calculates the `y` coordinates:

    positions[posIdx].y = CONDITION_GRAPH_CENTER_Y - ((lineLength * gSineTable[sinIdx]) >> 8);

See that `gSineTable[sinIdx]`? It will get the value of the sine array in the `sinIdx` position. Here, `sinIdx` functions as `x` in `trig.c`.

Now, if you look a bit above that line, you'll see that `sinIdx` is set to `64` before anything happens! Even worse, every vertex adds another `51` to it!

A value of `13` is not possible now... but `64 + 51` is `115`! 

Unsurprisingly, `sinIdx` is set in a way that gets the correct sines for each vertex of a pentagon. Cool code! 

Let's modify it so it gets the correct sines for an _**hexagon**_!

***

Now let's take a perfect hexagon, resting on one of its vertices, just like we're gonna display it on the screen.

The first vertex of the right half is at an angle of `30°` from the center. 

`sin(30°)` is `0.5`, so let's find anything that comes the closest to it in the array. `0.4921875` would be it, so `x` can be `21`, `107` and `277`.

`21` seems too small, so we'll start at `107`.

`107 - 64 = 43`, so we could change that `51` to a `43` and call it a day, right?

...well, you can try adding 43 over and over and check the results. They are not very accurate.

Don't let that dissuade you, though. We can tweak those coordinates on the fly _**really**_ easily.

For instance, if we do this simple modification:

```diff
        if (posIdx == GRAPH_CUTE)
-            sinIdx ++;
+            sinIdx --;
```

And make it so it happens not only when in the `CUTE` `posIdx`, but also in the `TOUGH` one:

```diff
-        if (posIdx == GRAPH_CUTE)
+        if (posIdx == GRAPH_CUTE || posIdx == GRAPH_TOUGH)
```

All of a sudden, everything falls into place. Try this and look at the values you get on the array for each angle.

`0.4921875` , `-0.4921875` , `-1` , `-0.4921875` , `0.4921875`  (the top vertex doesn't use the sine table)

They are spot on, yessir!

***

...but I forgot the most important thing: **DRAWING THE DAMN HEXAGON**!

We should have an asset ready by now, since both the `sConditionToLineLength` array and the `lineLength` variable depend on how big you want your shape to be!

Besides, the `menu_specialized.h` header file also needs to be changed according to our new asset!

So, let's get drawing. Take the `graph.png` file in `graphics/pokenav/condition`, and remove that pesky pentagon!

And please, _**for the love of god**_, use `Aseprite` for this. Nothing even comes close to it regarding pixel-art.

Now, draw a vertical line where the center of the pentagon was. Try to draw a regular hexagon as best as you can, and make sure it fits inside of the light blue area of the image.

Once you're satisfied, measure the distance between the center of your hexagon and its top vertex. In pixels, obviously.

Let's go to that `sConditionToLineLength` array and modify its values. Its... _**two hundred and fifty-six**_ values... have fun! Make sure that the last values are equal to that measurement you did earlier. The first values can be whatever you want. Just make the numbers progressively bigger. 

***

Now to that header file, `menu_specialized.h`:

        #define CONDITION_GRAPH_TOP_Y  56
        #define CONDITION_GRAPH_BOTTOM_Y 121
        #define CONDITION_GRAPH_HEIGHT  (CONDITION_GRAPH_BOTTOM_Y - CONDITION_GRAPH_TOP_Y + 1)
        #define CONDITION_GRAPH_CENTER_X 155
        #define CONDITION_GRAPH_CENTER_Y ((CONDITION_GRAPH_BOTTOM_Y + CONDITION_GRAPH_TOP_Y) / 2 + 3)

See these? The names are pretty self-explanatory, right? 

You want to change these values according to your asset. But you don't have to be exactly accurate; in fact, **leave some leeway**, so nothing breaks like it did with clueless me for the longest time. Just go like 5-10 pixels over the actual value and you'll be fine.

For that last `define` though, you can just remove that nonsense and input the actual coordinate like with the `define` above it.


***

If you want to display IVs instead of EVs, just change the length of the `sConditionToLineLength` array to 32 members, and replace that `MAX_CONDITION`(255) with `MAX_PER_STAT_IVS` (31). Change the progression accordingly.

And that's all! Test it, tweak the `posIdx`'s until you're happy, and enjoy!

Hope I was of help, and that I made myself clear enough. Cheers!