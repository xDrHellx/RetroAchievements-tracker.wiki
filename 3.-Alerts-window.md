Window for showing animated alerts when a tracker timer update detects new achievement unlocks.  
Also includes a Mastery alert when all achievements are unlocked on an update.

# Window

**Chromium requires a user interact with a page before video elements will play. The video type should be `.webm` extention for best usage**

![Alerts Window](https://i.imgur.com/gcdeyWL.png)

## Achievement Pop

![Alerts Window 2](https://i.imgur.com/WLWF61k.png)

## Customization

- `Window Background` Changes the background color of the window.
- `Border` Changes the background color as well as enable/disable of the border around the achievement.
- `Advanced` If checked, will allow for individual font/color selection for `title`, `description`, `points`, and the separator `line`.
- Font customization allows for changing `Font Family`, `Font Color`, `Font Outline`, `Font Outline Color`, and `Font Outline Size`.
- `Play` Replays the last achievement earned or a mastery alert respectively.
- `Custom` If enabled, will allow for a custom alert for achievement pop and set mastery.
- `File` Allows for updating the custom achievement `.webm` file.
- `Edit` If enabled, will show the custom alert file to make adjust position and scale easier.
- `X Position` Sets the `left` position for the alert video.
- `Y Position` Sets the `top` position for the alert video.
- `Scale` Sets the scale of the alert video.
- `Animate In Time` The time in milliseconds that the alert video at which the achievement/mastery information should begin to animate towards the center.
- `Animate In Duration` The amount of time in milliseconds that the achievement/mastery information should animate inward for.
- `Animate In Direction` The direction the achievement should animate in. If set to STATIC, AnimateInDuration has no effect.
- `Animate Out Time` The time in milliseconds that the alert video at which the achievement/mastery information should begin to animate away from the center.
- `Animate Out Duration` The amount of time in milliseconds that the achievement/mastery information should animate outward for.
- `Animate Out Direction` The direction the achievement should animate out. If set to STATIC, AnimateOutDuration has no effect.