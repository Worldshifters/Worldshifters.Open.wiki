In this tutorial, we will go through the whole process of implementing a new character, taking for example [Maria Theresa](https://gbf.wiki/Maria_Theresa):

![](https://gbf.wiki/images/thumb/7/70/Npc_zoom_3040160000_02.png/288px-Npc_zoom_3040160000_02.png)

# Character identity

Start from the template character code provided [here](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs).

Each character must have a unique UUID, which you need to set [here](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L15) and implement the `NewInstance` static [method](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L17). You can use this [online UUID generator](https://www.uuidgenerator.net/) to obtain a new random UUID. Make sure that no other previously defined hero has the same ID as the one you choose.

Configure the general hero identity by giving him or her a `Name`, a `Gender`, a `Description`, a `Race`, an `Element` and a list of `WeaponProficiencies`. The `Race`, `Element` and `WeaponProficiencies` of the hero may be used to compute the damage dealt by the hero and other effects. For instance, heroes receive a bonus +20% stat boost for any equipment if the equipment type appears in the `WeaponProficiencies` list.

# Static stats

Each character has innate double and triple attack rates given in percentage: `BaseDoubleAttackRate` and `BaseTripleAttackRate`. For instance a `BaseTripleAttackRate` set to 90 means that by default, the character will perform triple attacks 9 times out of 10.

The hero maximum level `MaxLevel` determines the attack and HP or the hero when it reaches this maximum level: `MaxAttack` and `MaxHp`. For characters with a maximum level of 100, `AttackLevels` (respectively `HpLevels`) must be arrays with a single element: the attack (respectively the HP) of the character at level 80. For characters with a maximum level of 80, you can omit (remove) the parameters `AttackLevels` and `HpLevels`. `MaxLevel` should either be 80 or 100.

The list of `AvailablePerkIds` is a list of attribute enhancements that the hero can unlock after accumulating enough experience point. Each attribute can be enhanced up to 3 times (consuming 3 _points_), and at most 28 _points_can be allocated this way. While there are no minimum or maximum amount of perks, a good guidelines is to define 15 perks to offer players the choice to specialize their heroes in a certain way.

# Abilities

## Passive abilities

The next sections, `PassiveAbilities` and `UpgradedPassiveAbilities`, are purely descriptive and will only be used to render the character card:

![](https://i.imgur.com/baSBjcE.jpg)

In the case of Maria Theresa, that would give us: [link](https://gist.github.com/Masuzu/de54192f5a5140c186038d2a8fdecb12)
 
Note how upgrades are defined, the same pattern is used for the hero abilities. Even though Maria Theresa does not have any upgrade passive effects, let's imagine that when she reaches level 90, her first ability (_Aurum Sword_) is upgraded to _Aurum Sword+_.

To express this idea of the first passive ability, nothing is more straightforward:
```
UpgradedPassiveAbilities =
{
    new PassiveAbilityUpgrade
    {
        Ability = new PassiveAbility
        {
            Type = PassiveAbility.Types.PassiveAbilityType.SupportSkill,
            Name = "Aurum Sword+",
            Description = "Something strong!",
        },
        RequiredLevel = 90,
        UpgradedPassiveAbilityIndex = 0,
    },
},
```

The character card of Maria Theresa will display the upgrade passive ability _Aurum Sword+_ instead of _Aurum Sword_ once she reaches level 90. Note that indices (`UpgradedPassiveAbilityIndex`) start at 0.

What about adding new passive effects? In this case you simply need to omit the `UpgradedPassiveAbilityIndex` field, since no existing passive effect is upgraded.

```
UpgradedPassiveAbilities =
{
    new PassiveAbilityUpgrade
    {
        Ability = new PassiveAbility
        {
            Type = PassiveAbility.Types.PassiveAbilityType.SupportSkill,
            Name = "Aurum Sword+",
            Description = "Something strong!",
        },
        RequiredLevel = 90,
        UpgradedPassiveAbilityIndex = 0,
    },
    new PassiveAbilityUpgrade
    {
        Ability = new PassiveAbility
        {
            Type = PassiveAbility.Types.PassiveAbilityType.SupportSkill,
            Name = "Sword of Justice",
            Description = "20% boost to damage against Fire foes.",
        },
        RequiredLevel = 95,
        UpgradedPassiveAbilityIndex = 0,
    },
},
```