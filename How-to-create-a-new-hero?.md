In this tutorial, we will go through the whole process of implementing a new character, taking for example [Maria Theresa](https://gbf.wiki/Maria_Theresa):

![](https://gbf.wiki/images/thumb/7/70/Npc_zoom_3040160000_02.png/288px-Npc_zoom_3040160000_02.png)

[Character identity](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#character-identity)

[Static stats](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#static-stats)

[Abilities](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#abilities)
- [Passive abilities](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#abilities)
- [Active abilities (Skills)](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#active-abilities-skills)
  - [Offensive abilities](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#offensive-abilities) 
  - [Advanced effect configuration](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#advanced-effect-configuration)
  - [Abilities with casting requirements](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#abilities-with-casting-requirements)
  - [Healing effects](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#healing-effects)
  - [Applying status effects](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#applying-status-effects)
  - [Event callbacks](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#event-callbacks)
  - [Global variables](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#global-variables)

[Models and sprites](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#models-and-sprites)

[Where to go next?](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#where-to-go-next)

# Character identity

**Where to start?** 
After [setting up](https://github.com/Worldshifters/Worldshifters.Open#installation) your development environment, start by copying the template character code provided [here](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs).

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

What about adding new passive effects? In this case you simply need to set `UpgradedPassiveAbilityIndex` to `n` where `n` is the number of non upgraded passive effects of the characters (the n-th slot can be viewed as an empty passive effect being upgraded). For instance, the snippet below will add a 4th passive effect:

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
        UpgradedPassiveAbilityIndex = 3,
    },
},
```

## Active Abilities (Skills)

Now comes the exciting part, in which you define the effects of the hero abilities. Heroes can have up to 4 abilities, which are defined in the section [Abilities](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L161)

It is preferrable to have each ability defined separately in a separate method, as this allows to reuse the same code for a same ability but with slightly different effects (for instance, it is common to have abilities keep the same effects but have their cooldown reduced after they are upgraded).

### Offensive abilities

As an example let's consider Maria Theresa's first ability:

![](https://i.imgur.com/WTZvged.jpg)

To implement it, let's head to the `Ability1` [default implementation](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L246) and update the `Effects` section:

```
Effects =
{
    new AbilityEffect
    {
        Type = AbilityEffect.Types.AbilityEffectType.MultihitDamage,
        ExtraData = new MultihitDamage
        {
            Element = Element.Water,
            HitNumber = 2,
            DamageCap = 700_000,
            DamageModifier = 3.5,
        }.ToByteString(),
    },
},
```

An ability effect includes 2 things: the type of effect, `MultihitDamage` in our case, and the description of the effect, defined in the `ExtraData` part. The properties of `MultihitDamage` are self-descriptive, and the example provided above shows the minimum set of properties that you should always set when you define an effect of type `MultihitDamage`. The `DamageModifier` property defines the damage multiplier applied to your base damage for _each hit_ of the ability. What about the target you may ask? By default, there is always an implicit target when no explicit targetting is specified: the first enemy alive, or the one selected manually by a player.

The second part of the ability (dispelling a buff on the foe) is simply defined with another ability effect:
```
new AbilityEffect
{
    Type = AbilityEffect.Types.AbilityEffectType.ApplyStatusEffect,
    ExtraData = new ApplyStatusEffect
    {
        Id = StatusEffectLibrary.Dispel,
        BaseAccuracy = double.PositiveInfinity,
    }.ToByteString(),
},
```

`StatusEffectLibrary.Dispel` is a predefined effect which will remove a buff on the target hit (if applicable: some buffs are undispellable). Status effects are divided into 2 categories, buffs and debuffs. In this case, it is a debuff, so you have to provide the base accuracy of the effect as a percentage of chance of landing. In this example, we force the dispel effect to succeed all the time by setting `BaseAccuracy = double.PositiveInfinity`.

The first ability of Maria Theresa is now fully defined. You can find the whole implementation of this ability [here](https://gist.github.com/Masuzu/7a77c86247f385b255f695ea8f283fa2). Note how the cooldown of the ability is passed as a parameter of the method responsible for instantiating it, it comes in very handy to define the ability upgrade at level 55, without duplicating any code:

```
UpgradedAbilities =
{
    new AbilityUpgrade
    {
        RequiredLevel = 55,
        Ability = Abraxas(cooldown: 5),
        UpgradedAbilityIndex = 0,
    },
},
```

You may also find this resource of use [How to apply status effects?](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-apply-status-effects%3F)

### Advanced effect configuration

Some ability effects can't be expressed as easily as above. Thanksfully, you can define effects much more complex, by implementing the `ProcessEffects` delegate method which takes 3 parameters: the reference to ability caster (Maria Theresa in our example), the selected target index, and a list of raid actions (which you can see as a a render queue used to play the animations resulting from using the ability in the client browser).

Let's consider Maria Theresa's second ability:

![](https://i.imgur.com/vwpU3Gi.jpg)

To obtain a reference on the hero targetted by the ability, we can use:

```
ProcessEffects = (mariaTheresa, targetPositionInFrontline, raidActions) =>
{
    var target = mariaTheresa.Raid.Allies.AtPosition(targetPositionInFrontline);
    // TODO
},
```

Note that you do not need to deal with any validation (checking whether the target exists and is alive: the core Worldshifters engine already handles all the validation checks for you).

All is left to do is iterating on each other ally who is alive and on the frontline, setting their HP and charge gauge to the same values as the selected target. This can be done as follows:

```
foreach(var hero in mariaTheresa.Raid.Allies)
{
    if (hero.IsAlive() && hero.PositionInFrontline< 4)
    {
        hero.Hp = Math.Min(hero.MaxHp, target.Hp);
        hero.ChargeGauge = Math.Min(hero.MaxChargeGauge, target.ChargeGauge);
    }
}
```

Finally, we set `AbilityTargetting = AbilityTargettingType.TargetSingleAliveFrontLineMember` so that the target selection menu appears when a player casts the ability. 

What about abilities without any explicit target? In this case, the value for the second parameter of the delegate method `ProcessEffects = (mariaTheresa, targetPositionInFrontline, raidActions) => ...` is the position of the enemy currently selected (positions are counted starting from 0: the first enemy will be at position '0' and the 3rd one at position '2').

The whole implementation of Maria Theresa's second ability can be found [here](https://gist.github.com/Masuzu/4ca70e2fadd289222ea3aa9685564ec7).

### Abilities with casting requirements

Sometimes, some abilities require some specific conditions to be met to be cast. You can define such conditions checks by implementing the `CanCast` delegate method which takes 2 parameters – the reference to ability caster and the selected target index, and which returns a pair (boolean equals to `true` if the ability can be cast, optional string with details as to why the ability can't be cast otherwise).

Maria Theresa's 3rd abilities is a perfect example of such a case:

![](https://i.imgur.com/6w1Hzoq.jpg)

This ability requires all the party members (in the frontline) to have at less than 25% HP left, which can be expressed as follows:
```
CanCast = (mariaTheresa, targetPositionInFrontline) =>
{
    foreach (var hero in mariaTheresa.Raid.Allies)
    {
        if (hero.IsAlive() && hero.PositionInFrontline< 4 && hero.HpPercentage >= 25)
        {
            return (false, "All allies must be in critical condition.");
        }
    }

    return (true, string.Empty);
},
```

### Healing effects

The cleanse and heal effects of the _Fedelta_ ability pictured above can be simply expressed as 2 ability effects, one of which you are already familiar with after implementing Maria Theresa's first ability (see [there](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#offensive-abilities) for a refresher):
```
new AbilityEffect
{
    Type = AbilityEffect.Types.AbilityEffectType.ApplyStatusEffect,
    ExtraData = new ApplyStatusEffect
    {
        Id = StatusEffectLibrary.RemoveDebuff,
        OnAllPartyMembers = true,
    }.ToByteString(),
},
new AbilityEffect
{
    Type = AbilityEffect.Types.AbilityEffectType.Healing,
    ExtraData = new Heal
    {
        HealingCap = long.MaxValue,
        OnAllPartyMembers = true,
        HpRecovered = long.MaxValue,
    }.ToByteString(),
},
```
Note the property `OnAllPartyMembers` which is used to target all the party members still alive in the frontline. The reverse `OnAllEnemies` is used to target all the remaining enemies. Heal effects also have a property `HpPercentageRecovered` which is the percentage of the hero maximum HP recovered by the heal effect. Setting it to 100 would fully heal a character, unless active debuffs reducing the healed amount are active. This is why we set `HpRecovered = long.MaxValue` (using `HpPercentageRecovered = double.PositiveInfinity` would also have resulted in the same result).

The order of the ability effects matters! So in this case the cleanse will be applied before healing.

### Applying status effects

In order to have the buff effects of Devotion of Justice stack with other similar attack, defense and critical rate buff effects, we will have to create new status effects instead of defining new `AbilityEffect`s of type `ApplyStatusEffect`. Thanksfully this can also be expressed with ease:

```
ProcessEffects = (mariaTheresa, targetPositionInFrontline, raidActions) =>
{
    mariaTheresa.Raid.Allies.ApplyStatusEffectsFromTemplate(
        new StatusEffectSnapshot
        {
            IsBuff = true,
            TurnDuration = 5,
            IsUndispellable = true,
        },
        raidActions,
        (DevotionToJusticeId, ModifierLibrary.None, 0),
        (DevotionToJusticeId + "_def_up", ModifierLibrary.FlatDefenseBoost, 100),
        (DevotionToJusticeId + "_da_up", ModifierLibrary.FlatDoubleAttackRateBoost, 45),
        (DevotionToJusticeId + "_ta_up", ModifierLibrary.FlatTripleAttackRateBoost, 30),
        (DevotionToJusticeId + "_dmg_cap_up", ModifierLibrary.FlatDamageCapBoost, 20));
},
```
In this snippet, we create several new `DevotionToJusticeId + "_xxx_up"` status effects variations, each of them characterized by the type of effect (modifier) applied (for instance, a defense boost `ModifierLibrary.FlatDefenseBoost`) and the strength of the effect, such as a 100% defense boost expressed in `(DevotionToJusticeId + "_def_up", ModifierLibrary.FlatDefenseBoost, 100)`. Status effects with the same modifier (such as `ModifierLibrary.FlatDefenseBoost`) will stack if they do not have the same ID. For instance, the status effect  `DevotionToJusticeId + "_def_up"` defined above would stack with another status effect with the ID `StatusEffectLibrary.DefenseBoostNpc`. You can create play around with different combinations and create very powerful effects.

Note how `raidActions` is passed to methods `ApplyStatusEffects` and `ApplyStatusEffectsFromTemplate`: as long as you want an effect or some animation linked to an effect to be rendered in the player browser, you have to pass around the list of actions to render.

We are nearly done with the implementation of the ability effects, all is left is the critical hit rate boost part granted by the _Devotion to Justice_ buff:

```
    mariaTheresa.Raid.Allies.ApplyStatusEffects(
        new StatusEffectSnapshot
        {
            Id = DevotionToJusticeId + "_crit_rate_up",
            IsBuff = true,
            TurnDuration = 5,
            IsUndispellable = true,
            Strength = 100, // The strength of FlatCriticalHitRateBoost effects is the percentage of chance to crit
            Modifier = ModifierLibrary.FlatCriticalHitRateBoost,
            ExtraData = new CriticalHit
            {
                DamageMultiplier = 0.5, // +50% damage for critical hits triggered by this effect
            }.ToByteString(),
        },
        raidActions);
```
As you can see above, some status effects types such as [FlatCriticalHitRateBoost ](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Abstractions/ModifierLibrary.cs#L68) require additional configuration details to be provided, which is done with `ExtraData`. When it is the case, the documentation of the [status effect type](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Abstractions/ModifierLibrary.cs) or [predefined status effect ID](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Abstractions/StatusEffectLibrary.cs) will include such a mention.

More on [how to apply status effects?](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-apply-status-effects%3F)

### Event callbacks

You can listen to several raid events and take action as a result. For instance, you can trigger an ability when Maria Theresa enters the frontline from the backline, which can be expressed as follows:

```
OnEnteringFrontline = (mariaTheresa, raidActions) =>
{
    TheEmpressUpright().Cast(mariaTheresa, raidActions); // Ability defined in another private static method
},
```

The list of available events on which you can hook on can be found [here](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Abstractions/Hero/Hero.cs#L74).

### Global variables

Each hero maintains a set of global variables persisted for all the duration of a raid. This is especially useful when you want to perform actions if some previous condition was met in a previous turn. For instance, to have Maria Theresa's _The Empress Upright_ effect triggered only once, you can set a boolean variables the first time the effect is triggered:
```
OnEnteringFrontline = (mariaTheresa, raidActions) =>
{
    if (mariaTheresa.GlobalState.ContainsKey("nonce"))
    {
        return;
    }

    mariaTheresa.GlobalState["nonce"] = TypedValue.FromBool(true);
    TheEmpressUpright().Cast(mariaTheresa, raidActions);
},
```

# Models and sprites

Through this example, you noticed that `ModelMetadata` were never mentioned. They describe resources produced by [Adobe Animate](https://www.adobe.com/products/animate.html), which can export animations as collection of files including a Javascript file and zero or a few sprite sheets. In each exported Javascript animation, a constructor (in the same sense as constructors of C# classes) is used to instantiate the animation (whether it is a character or a visual effect when an ability is cast for instance). A different `ModelMetadata` is used for:
- the hero itself
- the one-for on-hit effect
- the special attack animation
- abilities (skills)

To sum up, to define an animation for a hero, skill:
- Javascript path, required. [Example](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L254).
- Name of the constructor, required. [Example](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L255).
- 0 or more sprite sheets, defined by the `ImageAssets` field. [Example](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero/Template.cs#L256). Each `ImageAsset` includes a path and a `Name` which is used in the aforementioned Javascript to reference that image. Unless you change the output names of the files exported by Adobe Animate, `Name` should be the file in your `Path` but without its extension. See for instance:
```
new ImageAsset
{
    Name = "ab_all_3040038000_02",
    Path = "npc/25a06a88-ac5a-45eb-9d1c-ca007f4ad82f/abilities/0/ab_all_3040038000_02.png",
},
```

Paths should not be absolute once a character becomes an official party of the production version but relative, except during tests. To indicate that a path is relative, `ModelMetadata` and `ImageAsset` classes also have a property `IsAbsolutePath`, by default set to `false`.

# Where to go next?

A lot of examples are given in [Worldshifters.Open/Hero](https://github.com/Worldshifters/Worldshifters.Open/blob/master/Worldshifters.Open/Hero) covering a wide variety of situations, some of which could have some similarities for your envisioned use cases.

If you are new to GitHub, you may want to check [how to submit changes](https://github.com/Worldshifters/Worldshifters.Open/wiki/Proposing-new-changes). Changes are periodically and automatically pushed to the production version of Worldshifters for tests and integrated once they are validated in actual raid conditions (everyone likes overpowered characters but some balance has to be kept!).

Keep creating!