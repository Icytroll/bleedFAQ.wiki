_Updated for season 4_

## Snapshotting

A fundamental aspect of bleeds and dots in general is that they can snapshot dmg bonus effects at the moment a bleed is applied, meaning that for example if a target is vulnerable for 2 seconds and a bleed is applied during that time, the bleed amount will retain the vulnerable dmg bonus for the whole of its duration even after the vulnerable debuff runs out. Same goes for the generic x25% Berserking dmg bonus, if we're berserking at the moment we apply a bleed, the x25% dmg bonus from berserking stays for the duration of that bleed application until it runs out.

For the example of the vulnerable dmg bonus, the dmg calculation for a bleed application would look like the following for the cases of a target not being, and being vulnerable:

```
Target NOT vulnerable at bleed application:
dotDmg = wpnDmg
       * skill%
       * (1+mainstat/1000)
       * (1+additive%)
       * (other multipliers)

Target IS vulnerable at bleed application:
dotDmg = wpnDmg
       * skill%
       * (1+mainstat/1000)
       * (1+additive%+vulnerable%)
       * (1.2) [vulnerable multiplier]
       * (other multipliers)
```

## Dynamic multipliers (non-snapshot)

With dynamic multipliers we mean effects that are not snapshotted to a bleed when it is applied to a target, rather the effect only increases bleed tick damage while the effect is active on the target. With most dmg effects being snapshot-able in Diablo 4, these dynamic multipliers are few and far between, and for barbarians the list of dynamic multipliers for bleed dmg includes:

- Cut to the Bone (bleed dmg increase on vulnerable targets)
- Ancient's Oath (steel grasp debuff)

The downside of dynamic multipliers is that bleed ticks is the only thing that is affected by them, the bleed amount itself from which the bleed ticks are calculated is not increased. This has the effect that dynamic multipliers has no effect on the damage caused when consuming a bleed with Rupture since the bleed amount on the target is not increased.

<p align="center">
    <img src="images/cttb.png">
</p>

As an example, if we apply a bleed on a permanently vulnerable target that results in a 100 dmg bleed, we will get 10 ticks of 10 dmg over a period of 5 seconds. If we then have say we have 5 points in Cut to the Bone, we're then increasing the bleed ticks by 25% and we instead get a 100 dmg bleed with 10 ticks of 12.5 dmg. If we were to use Rupture on the target halfway through the bleed for both cases we'd Rupture for 50 dmg, while the bleed ticks would've dealt 50 and 62.5 dmg respectively up until the point where we consume the bleed.

Go to next page [Stacking a bleed](Stacking_A_Bleed)
