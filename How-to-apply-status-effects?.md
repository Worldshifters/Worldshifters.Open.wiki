A lot of the heroes revolve around status effects, through which they effect the raid participants. Whether it is to enhance or curse another character, status effects come into play. There are several way to apply status effects in Worldshifters depending on your use case.

[Example tutorial introduction to status effects](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#applying-status-effects)

Status effects are divided into 2 categories, buffs and debuffs. Buffs have to set the property `IsBuff = true` and debuffs have to set the property `BaseAccuracy = <some positive value>`. The `BaseAccuracy` is the base percentage of chance to land a debuff.

A status effect (defined via the class `StatusEffectSnapshot`) can be applied as follows:

Status effects with the same `Id` override each other with the following rules:
- if the status effect is stackable (it has its `IsStackable` field), then its strength will increase based on any existing effect with the same ID, up to `StackingCap`. Note that the `StackingCap` can either be negative too, for instance when applying a stackable defense down debuff. The duration of the new resulting status effect is the longest remaining duration between the existing and new effect.
- otherwise, the status effect with the strongest `Strength` value is kept. If an existing effect with the same `Id` and same `Strength` was already present, then the one with the longest remaining duration will be applied.

Status effects which are turn based should have `TurnDuration` set to a strictly positive value. Time based status effects should do the same but with their `RemainingDurationInSeconds` field. A `TurnDuration` of 1 means that the status effect will end after the end of the turn (once the affected character finishes attacking).
Status effects can be persisted beyond death and remain when the character will be resurrected for instance, by setting the field `IsPassive` or `IsUsedInternally` to `true`, as long as its remaining duration is greater than 0.
Status effects with `IsUsedInternally` are not rendered on the client side (the player) but are still applied and used in calculations internally.

Applying status effects with the same ID but different duration units (turn count versus duration in seconds) results in undefined behaviour.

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