A lot of the heroes revolve around status effects, through which they effect the raid participants. Whether it is to enhance or curse another character, status effects come into play. There are several way to apply status effects in Worldshifters depending on your use case.

[Example tutorial introduction to status effects](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#applying-status-effects)

Status effects are divided into 2 categories, buffs and debuffs. Buffs have to set the property `IsBuff = true` and debuffs have to set the property `BaseAccuracy = <some positive value>`. The `BaseAccuracy` is the base percentage of chance to land a debuff.

Status effects are defined via the class `StatusEffectSnapshot` and can be applied on a character (either an ally or enemy) as follows:

character.ApplyStatusEffect(new StatusEffectSnapshot
    {
        Id = StatusEffectLibrary.Dodge,
        Strength = 2, // Dodge any damage or debuff for 2 turns: the stacks are not consumed if no damage or debuff is received during a turn. Refer to the documentation of each predefined status effect StatusEffectLibrary for more details
        TurnDuration = 3, // The effect will fade away at the end of the 3rd turn (the turn in which the effect was applied counts for 1 turn)
    });

# Overriding rules

Status effects with the same `Id` override each other with the following rules:
- if the status effect is stackable (it has its `IsStackable` field set to `true`), then its strength will increase based on any existing effect with the same ID, up to `StackingCap`. Note that the `StackingCap` can be negative too, for instance when applying a stackable defense down debuff. The duration of the new resulting status effect is the longest remaining duration between the existing and new effect.
- otherwise, the status effect with the strongest `Strength` value is kept. If an existing effect with the same `Id` and same `Strength` was already present, then the one with the longest remaining duration will be applied.

It is also possible to ignore those status effect rules and override any existing status effect with the same `Id` as the one to apply as follows:
```
myHero.ApplyStatusEffect(
    new StatusEffectSnapshot
    {
        Id = StatusEffectLibrary.Dodge,
        Strength = 1,
        TurnDuration = 5,
    },
    overrideExistingEffects: true,
    raidActions: raidActions); // Pass raidActions as parameter if you want the "apply status effect to hero" animation to be played
```

# Effect duration

Status effects which are turn based should have `TurnDuration` set to a strictly positive value. Time based status effects should do the same but with their `RemainingDurationInSeconds` field. A `TurnDuration` of 1 means that the status effect will end after the end of the turn (once the affected character finishes attacking). As a result, status effects applied during attacks need to have `TurnDuration > 1` if you want them to still remain active the following turn.

Status effects can be persisted beyond death and remain when the character will be resurrected for instance, by setting the field `IsPassive` or `IsUsedInternally` to `true`, as long as its remaining duration is greater than 0.
Status effects with `IsUsedInternally` are not rendered on the client side (the player) but are still applied and used in calculations internally. All status effects qualified as debuffs (their field `IsDebuff` will be set to `true` _after_ they are applied) can be dispelled, unless you set their `IsUndispellable` to `true`.

Applying status effects with the same `Id` but different duration units (turn count versus duration in seconds) results in undefined behaviour.

# Visibility in multiplayer raids

Status effects are visible to each raid participant, unless you set the field `IsLocal` to `true`. In this case, the effect will only apply to your party and won't have any effect for the other raid participants!

# Custom status effects

Status effects with `Id` values taken in `StatusEffectLibrary` have predefined effects, but offer a limited set of combinations. As mentioned earlier, status effects override each other if they have the same `Id`.  Examples of similar effects include `StatusEffectLibrary.DefenseDownNpc` and `StatusEffectLibrary.DefenseDownSummon` for instance, but what if you wanted to have a defense down status effect stacking with those 2? It is also possible to define custom status effects with a custom `Id`, by using the `Modifier` field. The `Modifier` of a status effect defines the category of the effect. Possible values are listed in `ModifierLibrary`, with additional details for each. For example, to create a new custom "30% defense down" effect, you could code it as:
```
myHero.ApplyStatusEffect(
    new StatusEffectSnapshot
    {
        Id = "my_hero/custom_def_down",
        Strength = -30,
        Modifier = ModifierLibrary.FlatDefenseBoost,
        TurnDuration = 10,
    },
    raidActions: raidActions); // Pass raidActions as parameter if you want the "apply status effect to hero" animation to be played
```

As some status effects are characterized by additional parameters specific to them, you may have to initialize the `ExtraData` field of these effects. Such cases are detailed by the `StatusEffectLibrary` id or `ModifierLibrary` modifier used. For instance, critical hit effects require the additional damage multiplier to be provided separately:
```
// 100% chance to deal 20% additional damage
myHero.ApplyStatusEffect(new StatusEffectSnapshot
{
    Id = "my_hero/custom_crit_effect",
    Modifier = ModifierLibrary.FlatCriticalHitRateBoost,
    IsUndispellable = true,
    TurnDuration = 1,
    Strength = 100,
    ExtraData = new CriticalHit
    {
        DamageMultiplier = 0.2,
        }.ToByteString(),
    });
```

# Applying multiple effects

In some cases, you may want to apply multiple status effects sharing similar characteristics, using a "template" status effect. You can do so as follows:

```
var EntrancedId = "my_hero/entrance";
myHero.ApplyStatusEffectsFromTemplate(
    new StatusEffectSnapshot
    {
        IsUndispellable = true,
        TurnDuration = 1,
        IsUsedInternally = true,
    },
    (EntrancedId + "/da_up", ModifierLibrary.FlatDoubleAttackRateBoost, 100),
    (EntrancedId + "/ta_up", ModifierLibrary.FlatTripleAttackRateBoost, 50),
    (EntrancedId + "/atk_up", ModifierLibrary.FlatAttackBoost, 30),
    (EntrancedId + "/ca_dmg_cap_up", ModifierLibrary.FlatChargeAttackDamageCapBoost, 20));
```