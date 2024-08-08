_Updated for season 5_

# Gushing Wounds

Gushing Wounds is a Barbarian Key Passive that greatly augments all of our bleeds by letting them interact with our Critical Strike Chance (CHC) and Critical Strike Damage (CSD), where bleeds and dots in general do not get to interact with critical strike effects. The ability tooltip can be seen below, however I'd like to rewrite that description with how it actually works in-game:

**_When causing an enemy to bleed, you have a chance equal to [the "Critical Strike Chance" stat in your statsheet] to increase the bleed by 70%[x], and also increased by 100%[+] of [the "Critical Strike Damage" stat in your statsheet]._**

In season 5 this boils down to the additive part of our damage breakdown when a bleed crits to be:

`... * (1 + additive% + statsheetCSD%) * 1.7 * ...`

_Supporting data can be found in [this Google sheet](https://docs.google.com/spreadsheets/d/1B_uKunScJFTG3Vi_gqjrGFvlijiJHUC0vmwYIIs61XA/edit?gid=10232420#gid=10232420)_

<p align="center">
    <img src="images/GW.png">
</p>

In short, Gushing Wounds directly uses the numbers in the "Critical Strike Chance" and "Critical Strike Damage" categories from the stat sheet to calculate if a bleed crits and how big that crit is going to be. For example, in the below image a bleed would have a 67.7% chance to have its total bleed amount increased by 3672.6%.

<p align="center">
    <img src="images/statsheetCrit.png">
</p>

This is very unusual because almost every single ability in the game does **not** use the up-front stat sheet values to calculate their values, but the **raw** amounts gained from gear and paragon boards (green box in the image below). You might ask, well aren't the immediatetly up-front values correct? Yes and no, though more no than yes.

The magenta value is an attempt to incorporate all the critical damage effects that are currently active on a player, both additive CSD that you see with a (+), as well as multiplicative effects that are shown with a (x). The total CSD number in magenta is calculated as follows:

```
totalStatSheetCSD = (1+rawCSD%)*(1+50%)*(1+HH%)*(1+GF%) - 1
```

where `rawCSD%` is the number shown in the green box, `HH%` is the multiplicative amount gained via the Heavy Handed skill passive, and `GF%` is the x100% CSD bonus gained from equipping the mythic unique sword, The Grandfather. Though there are more than just Heavy Handed and Grandfather that provides a multiplicative CSD bonus, for barbarians they are the only ones that affect the statsheet CSD, meaning they are the only ones to affect how much bleeds are scaled by when they crit via Gushing Wounds.

One thing to be clear about with the total statsheet CSD is that it tries to tell you the amount of damage you will do when you crit, not the amount that is added onto a regular attack when critting. Not only can this be slightly unintuitive depending on how one thinks about critical strikes in general, but it's certainly misleading in the sense that this value is described as "Extra damage granted to Skills when they Critically Strike", which is absolutely not the general case when a crit is calculated. I won't go too far into this here, just know that you should **never** assume that the magenta value is being used by the game for calculations, it's merely an (incorrect) attempt by Blizzard to show the player how hard their crits hit for. **Always** use the raw CSD value (green) to do calculations with.

<p align="center">
    <img src="images/rawCrit.png">
</p>

With all that being said, Gushing Wounds is a rare exception to this pattern of the game using raw values for calculations.

## Using Gushing Wounds in damage calculations

As stated further up, Gushing Wounds augments the additive part of the damage calculation for bleed crits in the following way:

```
Without GW:
additive_mult    = (1 + additive%)

With GW:
GW_additive_mult = (1 + additive% + StatSheetCSD%) * 1.7
```

If we wanted to rewrite the GW version to use the raw CSD% from gear and paragon, we get:

```
GW_additive_mult = (1 + additive% + (1+rawCSD%)*(1+50%)*(1+HH%)*(1+GF%) - 1) * 1.7
                 = 1.7*additive% + (2.55+2.55*rawCSD%)*(1+HH%)*(1+GF%)
```

and for the case where no crit damage multipliers are present the above simplifies to:

```
GW_additive_mult = 1.7*additive% + 2.55 + 2.55*rawCSD%
```

This means that if we for example have 1000% total additive damage and 820.4% raw CSD with no additional CSD multipliers, a bleed that crits via Gushing Wounds will have an augmented additive multiplier of:

```
GW_additive_mult = 1.7*1000% + 2.55 + 2.55*820.4%
                 = 40.47
```

When pairing the `GW_additive_mult` formula with critical strike chance (CSC) for use in general damage calculations to get an average of crit and noncrit damage, we get the following:

```
GW_average_additive_mult = (1-CSC%)*(1+additive%) + CSC%*( 1.7*additive% + (2.55+2.55*rawCSD%)*(1+HH%)*(1+GF%) )
```

For a general damage calculation the above would be included in a way such as:

```
GW_average_dmg = weaponDmg
               * skillDmg%
               * (1 + strength/1000)
               * [ (1-CSC%)*(1+additive%) + CSC%*( 1.7*additive% + (2.55+2.55*rawCSD%)*(1+HH%)*(1+GF%) ) ]
               * ...
```

## Comparing season 4 and season 5 versions of Gushing Wounds

(Disclaimer, the below images are only valid for crits, they do not show general dmg increases)

The first 2 images in the below figure shows the damage increase of having Gushing Wounds in season 4 and season 5 as a funcion of statsheet CSD% and total additive dmg. We can see that in season 4 Gushing Wounds was a pure CSD multiplier that didn't rely on additive dmg, and you could reach multipliers of x80 or more with sufficient CSD. In season 5 the formulation changed to require additive dmg be taken into account when calculating the gain of Gushing Wounds, as shown in the 2nd image. You would theorically still be able to have an x80 gain with Gushing Wounds, but that requires having basically no other additive dmg but CSD which would likely be inefficient in terms of damage ouput.

The 3rd image is a relative comparison between season 4 and season 5 Gushing Wounds, showing how much worse the S5 version is compared to S4. For example, if I have 1500% total additive dmg and 5000% statsheet CSD, my bleed crits will be doing approximately x10 times less damage in S5 compared to S4.

<p align="center">
    <img src="images/GW_S4_S5.png">
</p>

An interesting behaviour also occurs in the S5 formulation with CSD multipliers that affect the statsheet CSD. Because the statsheet CSD dmg is now used in the additive bucket, CSD multipliers like Heavy Handed and Grandfather (GF) generally do not result in bleed crits being the stated amount bigger (like 100% bigger in the case of GF), that will only be the case when we have 0% additive dmg. Rather, in the general case with some mixture of additive and CSD dmg, CSD multipliers will result in less than their stated amount as seen in the right-hand image below.

This effect was reversed with Gushing Wounds in season 4 (see left-hand image below), where CSD multipliers in the **worst** case would result in a damage increase of their stated amount at an infinite amount of CSD%, which for less and less CSD% would maximize at an increase of 23.5% of the CSD multiplier with 0% raw CSD.

So all in all, both raw CSD% and CSD multipliers are nerfed considerably for Gushing Wounds in season 5.

<p align="center">
    <img src="images/GW_GF_multiplier.png">
</p>

Go to next page [Home](Home)
