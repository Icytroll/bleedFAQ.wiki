_Updated for season 4_

# Berserk Ripping and 2H sword expertise

### Berserk Ripping

The Berserk Ripping aspect is a special case of bleed for barbarian as the bleed damaged scales with the **base** damage of any direct damage you deal while berserking, and is not a fixed amount determined by a skill percentage via e.g. Flay or Rend, rather the bleed amount is determined by the aspects percentage. This can create some very powerful combinations if we can find interactions with very large direct hits that count as base damage. Note that with **base** damage we mean damage where critital strike and overpower effects are **not** included in the damage calculation.

<p align="center">
    <img src="images/BR.png">
</p>

Because Berserk Ripping works off of base damage there are some things to watch out for that do not interact with it and thus doesn't boost the resulting bleeds. A non-exhaustive list of things that do and don't interact with Berserk Ripping includes:

These **DO** work

- Weapon dmg
- Skill%
- Mainstat
- Berserking (x25% global multiplier)
- All dmg affix
- Physical dmg affix
- With bleeding dmg affix
- Berserking dmg affix
- Healthy dmg affix
- Fortified dmg affix
- Vulnerable dmg affix (if vulnerable when direct hit lands)
- Critical strike dmg affix (via GW)
- Elements aspect (physical buff)
- Inner Calm aspect
- Retribution aspect
- Paingorger's unique
- Bash Cleave tempers
- Counteroffensive passive
- Pit Fighter passive
- Slaying Strike passive
- Dust Devils
- Earthquakes

These **DO NOT** work

- Vs bleeding dmg affix
- Basic dmg gems/affix
- Core dmg affix
- Death Blow dmg temper
- Charge dmg temper
- Kick dmg temper
- Dust Devil dmg temper
- Dust Devil dmg Twister glyph
- Wallop passive
- Enhanced Death Blow (increased boss dmg)
- Enhanced Lunging Strike
- Furious Upheaval
- Aspect of Adaptability
- Aspect of the Moonrise (basic dmg portion)
- Edgemaster's aspect
- Ramaladni's Magnum Opus unique
- Rage of Harrogath unique (causing enemies to bleed reduces ability cooldowns)

As a rule of thumb these lists also apply to 2H sword expertise, however there are a few limitations which we'll get into below.

## 2H Sword expertise

2H sword expertise is part of the Technique/Arsenal system that's available to Barbarians. It's made up of two parts:

- A technique part (boxed in green)
- A usage part (boxed in orange)

The technique part which is the same-ish effect as Berserk Ripping can be equipped at any time regardless of which weapon you're currently using, while the usage part which increases your bleed damage after killing enemies only is active while you're using (holding in your hands) a 2H sword. The technique part is what's most commonly referred to when talking about 2H sword expertise, and we'll be doing the same going forward.

We should note that when 2H sword expertise is put in the technique slot while also using a 2H sword the technique part is doubled from `20%` to `40%`, which is indicated by the `[+]` in the description.

<p align="center">
    <img src="images/2h.png" height=450>
</p>

Mechanically there's no difference between Berserk Ripping and 2H sword expertise, they both convert some percentage of the direct hits base dmg to a bleed on the target, however 2H sword expertise is limited to the following compared to Berserk Ripping:

- Whenever you're using a skill where a weapon can be assigned, 2H sword expertise does work on the direct **base** damage that the skill does (excluding skill), anything beyond that and 2H sword expertise will not convert direct hits to a bleed.
- On the other hand Berserk Ripping works on virtually all damage that you yourself do (exceptions being Rupture dmg and the Skullbreaker aspect, as well as damage caused by Call of the Ancients)

In short, if a skill "Requires" a weapon in the tooltip (be it any, blunt, dual-wield or slashing), 2H sword expertise will work with it (as shown with Leap below), whereas if there's no requirement of a weapon in a skill tooltip it doesn't work with 2H sword expertise (as shown with Ground Stomp).

<p align="center">
    <img src="images/Leap.png" height=450>
    <img src="images/GroundStomp.png" height=450>
</p>

Some notable examples to show this difference:

- Ground stomp can't have a weapon assigned to it, so you don't get a bleed via 2H sword expertise, whereas Berserk Ripping will cause a bleed if you're enraged when using Ground Stomp.
- Kick dmg does not work with 2H sword expertise, whereas it will cause a BR bleed.
- Earthquakes will not cause 2H sword expertise, whereas each EQ tick causes a BR bleed.
- Dust Devils will not cause 2H sword expertise, whereas each DD hit causes a BR bleed.
- Paingorgers echo dmg does not work with 2H sword expertise, while BR does.

Go to the next page [Gushing Wounds](Gushing_Wounds)
