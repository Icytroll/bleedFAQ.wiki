_Updated for season 5_

## Predicting stacked DoT amount and tick damage on a target as a function of time

If we assume that we're continuously applying the same DoT to a target at some amount of attacks per second, then the expected total DoT `dotTotal` on a target as a function of time in seconds can be expressed via:

<p align="center">
    <img src="dotCalc/images/dotTotalFinal.png"height="110">
</p>

where `dotMax` is the value at which the total DoT amount will stop growing, and `dotAtk` is the DoT amount applied with each attack:

```
dotAtk = baseDmg * (1 + extraDotDuration)
dotMax = baseDmg * (1 + extraDotDuration)^2 * 5 * atks/second
```

with `baseDmg` being the DoT amount an attack applies **before** extra dot durations are taken into account. The formula for `dotMax` is how we came to the result of 16.667 ticking damage at the end of the [last section](Stacking_Bleed), where `100 * (1 + 0)^2 * 5 * 1/3 = 166.67` gives the max that we could stack the total DoT to, and dividing this result by 10 for a 5s DoT gives us the ticking damage of 16.667.

## Example with DoT simulation

Okay lets look at a short example using the above `dotTotal(t)` formula. Lets say we have the following setup using Flay:

```
baseDmg = 100
extraDotDuration = 50%
atks/second = 3
```

and our other variables become:

```
dotAtk = 150
dotMax = 3375
```

If we then simulate how a DoT evolves using the above, we get the below image where we see the DoT growing rapidly at the start and then taporing off as the DoT ticks start to approach the applied DoTs and the total DoT thus can't grow any bigger at the value of `dotMax = 3375`. The `dotTotal(t)` formula seems to predict the overall behaviour quite well.

<p align="center">
    <img align="center" src="images/dot_3_50.png" height=450>
</p>

The number of attacks per second results in smoothing out the total DoT, with higher attacks per second smoothing things out more. In this simulation we've used 1 attack per second instead of 3 and the DoT thus only stacks up to `dotMax = 100*(1+50%)^2*5*1 = 1125`.

<p align="center">
    <img align="center" src="images/dot_1_50.png" height=450>
</p>

In the above we assumed no variance at all, however in game that's rarely the case as most DoTs are subject to weapon variance. This variance means that if the tooltip of your DoT skill shows some DoT value, the game multiplies that value with a random number in the range `[0.8,1.2]` when attacking (if the DoT is also subject to skill variance this range is increased to `[0.72,1.32]`).
If we include this variance in a DoT simulation we see that even though there are ups and downs we're still able to predict the total DoT quite reliably.

<p align="center">
    <img align="center" src="images/dot_3_50_variance.png" height=450>
</p>

In the case of barbarians where Gushing Wounds exists (DoTs can crit) we add even more variance to the DoT, here we've used the worst case of variance with 50% crit chance, but even with this we can still see that the DoT tends to follow our prediction.

<p align="center">
    <img align="center" src="images/dot_3_50_variance_crit.png" height=450>
</p>

## Example with in-game tick dmg

### Without extra dot duration

Lets look at some in-game numbers as well just to make sure all this is not just some made-up nonsense. In this example I'm hitting 3 dummies with dual-wield Rend for about 40 seconds and then noting down the bleed ticks afterwards via a recording.

<p align="center">
    <img align="center" src="images/rend_dummies.png" height=450>
</p>

Notable in-game stats are (tested in Season 4):

```
Weapon dmg: 3342
Rend bleed modifier at 5/5: 134.4%
Strength: 1370
Additive dmg: 253.5%
Additive dmg w/o dmg vs healthy: 197.5%
Weapon speed: 1.1
Attack speed bonus: 76.5%
```

(note that I'm including additive dmg w/o dmg vs healthy because the dummies went below 85% health during testing). From all these stats we can calculate `dotAtk` and `dotMax` for the "with dmg vs healthy" case:

```
Variables with dmg vs healthy:
dotAtk  = 3342 * 134.4% * (1+1370/1000) * (1+253.5%) * (1-74%) / 10
        = 987.4
dotMax  = 987.4 * 5 * 60/21
        = 987.4 * 5 * 2.857
        = 13977.15
```

with `(1-74%)` being the inherent damage reduction of lvl 100 training dummies (74% DR), and we divide `dotAtk` by 10 to get tick dmg. The `60/21` part for `dotMax` represents attacks per second, which comes from the game operating with 60 fps for combat-animations and 76.5% attack speed with 1.1 weapon speed resulting in 21 frames between each Rend attack/animation. I won't go too much into it here, but we can't just assume that the atks/second parameter of `dotMax` can be calculated as `1.1*(1+76.5%) = 1.941` atks per second, we have to do what's called ´breakpoint testing` in order to get accurate in-game atks per second (read more about attack speed [in this Maxroll article](https://maxroll.gg/d4/resources/attack-speed-mechanics#breakpoints-header)).

Now that we have the variables for our stacked DoT prediction, we can plot the data gathered from the above dummy test and compare with our prediction:

<p align="center">
    <img align="center" src="images/rend_stacked_tick_dmg.png" height=450>
</p>

As we can see the green line (Prediction with dmg vs healthy) follows the initial bleed tick buildup quite nicely up until the point where the dummies go below 85% health and the additive dmg vs healthy stat stops working at ~15 seconds. After this point the bleed ticks stabilize towards a value that uses:

```
Variables w/o dmg vs healthy:
dotAtk  = 3342 * 134.4% * (1+1370/1000) * (1+197.5%) * (1-74%) / 10
        = 823.4
dotMax  = 823.4 * 5 * 60/21
        = 823.4 * 5 * 2.857
        = 11762.95
```

for the light-blue line (Prediction without dmg vs healthy).

### With extra dot duration

Now lets try a setup where we add extra dot duration to Rend using a max duration Ring of the Ravenous unique. Notable in-game stats are (tested in Season 5):

```
Weapon dmg: 3342
Rend bleed modifier at 5/5: 147%
Strength: 1485
Additive dmg: 278.3%
ExtraDotDuration: 160% (8s RotR)
Weapon speed: 1.1
Attack speed bonus: 68.5%
```

From all these stats we can calculate `dotAtk` and `dotMax`:

```
baseDmg = 3342 * 147% * (1+1485/1000) * (1+278.3%) * (1-74%)
        = 12008
dotAtk  = 12008 * (1+160%)
        = 31220
dotMax  = 12008 * (1+160%)^2 * 5 * 60/22
        = 12008 * (1+160%)^2 * 5 * 2.727
        = 1106892
```

We convert the above to bleed ticks so we can compare with what we observe in game:

```
dotAtkTick  = 31220 / (10*(1+160%))
            = 1200.8
dotMaxTick  = 1106892 / (10*(1+160%))
            = 42573
```

with `(1-74%)` being the inherent damage reduction of lvl 100 training dummies (74% DR) and The `60/22` part for `dotMax` representing attacks per second as was explained in the case above.

Now that we have the variables for our stacked DoT prediction, we can plot the data gathered from the above dummy test and compare with our prediction:

<p align="center">
    <img align="center" src="images/rend_stacked_tick_dmg_dot_duration.png" height=450>
</p>

where we see that the recorded in-game bleed ticks follow our prediction quite nicely.

## DoT tick damage

In order to convert the total DoT `dotTotal(t)` on the target into ticking damage we simply divide the whole expression by the amount of ticks for a DoT:

<p align="center">
    <img src="dotCalc/images/tickDamage.png"height="130">
</p>

and we can convert this to damage per second (dps) by replacing the 10 with a 5 in the denominator (2 ticks per second):

<p align="center">
    <img src="dotCalc/images/tickDps.png"height="130">
</p>

If we want the total damage done by ticks up to some time $t$, we have to integrate the `tickDps(t)` formula which gives us:

<p align="center">
    <img src="dotCalc/images/tickTotalDamage.png">
</p>

and if we want the averaged damage per second done by the DoT ticks up to some time t, we simply divide the `tickTotalDamage(t)` formula by `t`:

<p align="center">
    <img src="dotCalc/images/tickTotalDps.png">
</p>

### Time before some total DoT amount is attained

To calculate the elapsed time before `dotTotal(t)` reaches a percentage `pct` of `dotMax`, we can set `dotTotal(t)` equal to `pct*dotMax` and solve for the time `t_value`:

<p align="center">
    <img src="dotCalc/images/tValuePct.png"height="110">
</p>

with `ln` denoting the natural logarithm and `pct` having the range `dotAtk/dotMax <= pct < 1` (1 not allowed). If we're interested in how long it takes for the DoT to reach a generic value we can also just replace `dotMax*pct` in the nominator inside the logarithm with that value, with the permissable range then being `dotAtk <= value < dotMax`:

<p align="center">
    <img src="dotCalc/images/tValueValue.png"height="110">
</p>

## Where does this solution come from? (calculus ahead)

For those interested, this problem is very similar to that of finding the temperature `T` of a cup of coffee as it cools to room temperature `T_0`. These problems share the same form of governing relation, or, differential equation, namely that the derivative of our solution is a function of the difference between our solution and some target value, multiplied by a constant `k` specific to the problem:

<p align="center">
    <img src="dotCalc/images/dTdt.png" height="110">
</p>

and the solution of this problem has the form:

<p align="center">
    <img src="dotCalc/images/Tt.png" height="100">
</p>

where `C` is determined via an initial condition. In our case for determining the evolution of the total DoT amount on a target the differential equation looks like:

<p align="center">
    <img src="dotCalc/images/dotTotalDiff.png" height="110">
</p>

and our general solution is thus:

<p align="center">
    <img src="dotCalc/images/dotTotalGeneral.png" height="110">
</p>

For the initial condition of our problem I've chosen that at time `t = 0` we start attacking and thus apply our first dot with a value of `dotAtk`:

<p align="center">
    <img src="dotCalc/images/dotTotal0.png" height="110">
</p>

which when simplified and solving for `C` becomes:

<p align="center">
    <img src="dotCalc/images/C0.png" height="80">
</p>

<p align="center">
    <img src="dotCalc/images/C.png" height="80">
</p>

Plugging this into our general solution above gives the particular solution for `dotTotal(t)` that is stated at the top of this page (which is slightly reordered for better intuition):

<p align="center">
    <img src="dotCalc/images/dotTotal.png" height="110">
</p>

Go to next page [Berserk Ripping and 2H sword expertise](Bleeds_Direct_Hits)
