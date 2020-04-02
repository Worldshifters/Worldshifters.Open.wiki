All the character sprites have to be created through [Adobe Animate](https://www.adobe.com/products/animate.html), and published from Adobe Animate as a [HTML5 Canvas document](https://helpx.adobe.com/uk/animate/using/creating-publishing-html5-canvas-document.html). The published output should include a `.js` file and one or several sprite sheet (image) files (in some special cases when the animation only includes action script code, no sprite sheets may be generated).

Published assets from Adobe Animate CC 2015 to Adobe Animate CC 2019 are supported.

The canvas size to edit character should be set to 640 (width) x 648 (height). The center of mass of the character is located at position (0, 0).

# Frame label naming

Some frame labels have to be named specifically for the proper character animation to be played when:
- the character performs a single-hit normal attack: animation label `attack`
- the character performs a double-hit normal attack: animation label `double`
- the character performs a triple-hit normal attack: animation label `triple`
- the first hit of a multi-hit normal attack can have a different animation, in which case the character should define an animation label `short_attack`
- the character enters the scene: animation label `setup`
- the default waiting state when no other action is performed: animation label `stbwait`
- the character receives damage: animation label `damage`
- the character disappears from the stage: animation label `hide`
- the character is in critical health condition: animation label `down`
- the character dies: animation label `dead`

Special attack sprites and ability sprites should be defined separately.
Special attacks can render several smaller hits. Special attack sprites must call the action script method `mDamage(<hit number>)` with <hit number> from `0` to `n - 1` where `n` is the total number of hits performed during the character special attack so that each hit is rendered properly.

# Publish Adobe Animate characters

(Creative Cloud CC 2019)



# Predefined action script functions

- `showHUD`: show the raid UI
- `hideHUD`: hide the raid UI
- `mChangeMotion`: jump to another animation frame label. Takes as parameter a string which is the name of animation frame label to jump to.
- `mAnimShake(notUsed: string, duration: string, strength: string)`: shakes the screen