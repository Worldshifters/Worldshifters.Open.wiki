A lot of the heroes revolve around status effects, through which they effect the raid participants. Whether it is to enhance or curse another character, status effects come into play. There are several way to apply status effects in Worldshifters depending on your use case.

[Example tutorial introduction to status effects](https://github.com/Worldshifters/Worldshifters.Open/wiki/How-to-create-a-new-hero%3F#applying-status-effects)

Status effects are divided into 2 categories, buffs and debuffs. Buffs have to set the property `IsBuff = true` and debuffs have to set the property `BaseAccuracy = <some positive value>`. The `BaseAccuracy` is the base percentage of chance to land a debuff.