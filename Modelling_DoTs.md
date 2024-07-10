## Predicting stacked DoT amount and tick damage on a target as a function of time

If we assume that we're continuously applying the same DoT to a target at some amount of attacks per second, then the expected total DoT `dotTotal` on a target as a function of time in seconds can be expressed via:

$$\text{dotTotal}(t) = \text{dotMax} - (\text{dotMax}-\text{dotAtk}) * e^{-t\dfrac{\text{dotAtk * atks/second}}{\text{dotMax}}}$$

where `dotMax` is the value at which the total DoT amount will stop growing, and `dotAtk` is the DoT amount applied with each attack:

```
dotAtk = baseDmg * (1 + extraDotDuration)
dotMax = baseDmg * (1 + extraDotDuration)^2 * 5 * atks/second
```

with `baseDmg` being the DoT amount an attack applies **before** extra dot durations are taken into account. The formula for `dotMax` is how we came to the result of 16.667 ticking damage at the end of the [introduction](Introduction), where `100 * (1 + 0)^2 * 5 * 1/3 = 166.67` gives the max that we could stack the total DoT to, and dividing this result by 10 for a 5s DoT gives us the ticking damage of 16.667.

### Example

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

The number of attacks per second results in smoothing out the total DoT, with higher attacks per second smoothing things out more. In this simulation we've used 1 attack per second instead of 3 and the DoT thus only stacks up to `dotMax = 1125`.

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

### Where does this solution come from

I won't go through the derivation here, but for those interested the `dotTotal(t)` formula is the result of solving the 1st order linear differential equation

$$
\frac{d \text{dotTotal(t)}}{d t} + \frac{\text{dotAtk} * \text{atks/second}}{\text{dotMax}} * \text{dotTotal}(t) = \text{dotAtk} * \text{atks/second}
$$

with the initial condition

$$
\text{dotTotal(0)} = \text{dotAtk}
$$

We can check the solution by plugging the `dotTotal(t)` formula into the left-hand-side of the differential equation, after evaluating the derivative and simplifying a bunch we get a result of: $\text{dotAtk} * \text{atks/second}$, which matches the right-hand-side of the equation meaning our solution is valid.

### DoT tick damage

In order to convert the total DoT `dotTotal(t)` on the target into ticking damage we simply divide the whole expression by the amount of ticks for a DoT:

$$\text{tickDamage}(t) = \dfrac{\text{dotMax} - (\text{dotMax}-\text{dotAtk}) * e^{-t\dfrac{\text{dotAtk * atks/second}}{\text{dotMax}}}}{10*(1+\text{extraDotDuration})}$$

and we can convert this to damage per second (dps) by replacing the 10 with a 5 in the denominator (2 ticks per second):

$$\text{tickDps}(t) = \dfrac{\text{dotMax} - (\text{dotMax}-\text{dotAtk}) * e^{-t\dfrac{\text{dotAtk * atks/second}}{\text{dotMax}}}}{5*(1+\text{extraDotDuration})}$$

If we want the total damage done by ticks up to some time $t$, we have to integrate the `tickDps(t)` formula which gives us:

$$\text{tickTotalDamage}(t) = \dfrac{\text{dotMax} * t + \dfrac{\text{dotMax}}{\text{atks/second}} * \left(e^{-t\dfrac{\text{dotAtk * atks/second}}{\text{dotMax}}}-1\right) * \left(\dfrac{\text{dotMax}}{\text{dotAtk}}-1\right)}{5 * (1+\text{extraDotDuration})}$$

and if we want the averaged damage per second done by the DoT ticks up to some time t, we simply divide the `tickTotalDamage(t)` formula by `t`:

$$\text{tickTotalDps}(t) = \dfrac{\text{dotMax} * t + \dfrac{\text{dotMax}}{\text{atks/second}} * \left(e^{-t\dfrac{\text{dotAtk * atks/second}}{\text{dotMax}}}-1\right) * \left(\dfrac{\text{dotMax}}{\text{dotAtk}}-1\right)}{5 * (1+\text{extraDotDuration}) * t}$$

### Time before some total DoT amount is attained

To calculate the elapsed time before `dotTotal(t)` reaches a percentage `pct` of `dotMax`, we can set `dotTotal(t)` for the above equation equal to `pct*dotMax` and solve for the time `t_value`:

$$t_{value}(pct) = - \text{ln}\left(\frac{\text{dotMax} - \text{dotMax}*pct}{\text{dotAtk} - \text{dotMax}}\right) * \frac{\text{dotMax}}{\text{dotAtk * atks/second}}$$

with `ln` denoting the natural logarithm and `pct` having the range `dotAtk/dotMax <= pct < 1` (1 not allowed). If we're interested in how long it takes for the DoT to reach a generic value we can also just replace `dotMax*pct` in the nominator inside the logarithm with that value, with the permissable range then being `dotAtk <= value < dotMax`:

$$t_{value}(value) = - \text{ln}\left(\frac{\text{dotMax} - value}{\text{dotAtk} - \text{dotMax}}\right) * \frac{\text{dotMax}}{\text{dotAtk * atks/second}}$$

Go to next page [Snapshotting (WIP)](Snapshotting)
