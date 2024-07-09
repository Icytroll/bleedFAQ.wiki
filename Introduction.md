In Diablo 4 a bleed can be described as a physical damage over time effect that usually lasts for 5 seconds on an enemy, meaning physical and damage over time bonuses are always included when a bleed is applied to an enemy.

A few quick facts about bleeds:

- Lasts for 5s unless the bleed source specifically states otherwise
- Bleed damage is dealth periodically every 0.5s, with each damage instance being called a bleed tick
- Unlike direct damage, bleed damage cannot overpower or critically strike (unless we have Gushing Wounds, more on that later)

### Stacking bleeds

The subject of stacking bleeds ontop of each other, i.e. applying another bleed before the previous one runs out, deserves a short explanation.

Lets imagine that we're applying 100 bleed damage to a target every 3 seconds starting at t = 0 seconds. We can represent the first bleed application with the diagram below, where the x-axis represents time and the y-axis represents the tick damage of the current bleed, in this case for a normal bleed that ticks out over 5s we will get a total of 10 ticks each dealing 10 damage every 0.5s.

![Bleed stacking 1](images/bleedStack1.png)

Now what happens when we apply the next bleed at t = 3s? At this point 60% of the initial bleed has already ticked out on the target, meaning there's 40 bleed dmg remaining when we apply the next bleed.

![Bleed stacking 2](images/bleedStack2.png)

The game sees the remaining 40 bleed damage and the new 100 bleed damage, and combines them into 1 new bleed that will deal 140 bleed damage over the next 5s, starting at t = 3s. In the graph we can view this as the remaining bleed being "reshaped" into a 5s bleed with the new bleed ontop, with the new tick amount being 14 dmg every 0.5s.

![Bleed stacking 3](images/bleedStack3.png)

When the next 100 bleed damage is applied at t = 6s we simply repeat the procedure from above, the remaining bleed damage (in this case 40% of a 140 damage bleed = 56 bleed damage remaining) and the new 100 bleed damage is combined into a new bleed starting at t = 6s that lasts for 5s and ticks for 15.6 damage every 0.5s.

![Bleed stacking 4](images/bleedStack4.png)
![Bleed stacking 5](images/bleedStack5.png)

From this last graph we can already see a tendency that occurs when stacking a bleed up. Going from a tick damage of 10 to 14 to 15.6 when a new bleed was applied, it looks like the tick damage will stagnate at some point meaning we can't increase the bleed damage and thus the bleed ticks any further. It turns out that for this specific example that point will be having a bleed ticking for 16.667 damage, and in the next section we'll look at how we came to this number.

Go to next page [Modelling a bleed (WIP)](Modelling_Bleeds)
