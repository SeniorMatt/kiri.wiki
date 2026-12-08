Some settings have an "Edit as text" button. One entry per line. Empty lines are ignored, and lines Kiri can't read are skipped and named in the log (see [Reporting a bug](Reporting-a-bug)).

The actions are the names on the Shortcuts tab, for example `focus-right`, `column-move-left`, `window-close`, `desktop-next`.

### Gesture binds
Settings, Gestures & Overview.
```
<fingers>+<trigger>=<action>
```
Fingers: 3 to 5. Triggers: `SwipeLeft`, `SwipeRight`, `SwipeUp`, `SwipeDown`, `SwipeHorizontal`, `SwipeVertical`, `Swipe` (any direction, only for `window-drag`), `PinchIn`, `PinchOut`.

The defaults:
```
3+SwipeHorizontal=view-scroll
3+SwipeVertical=desktop-switch
4+SwipeVertical=overview
```
More examples:
```
4+SwipeLeft=column-move-left
Meta+4+SwipeRight=focus-right
MouseBack+3+SwipeLeft=focus-left
4+Swipe=window-drag
4+PinchIn=window-close
```
You can put `Meta`, `Ctrl`, `Alt`, `Shift` or a held mouse button (`MouseLeft`, `MouseRight`, `MouseMiddle`, `MouseBack`, `MouseForward`) in front. Add `@N` to run the action again for every N units of travel, for example `4+SwipeLeft=focus-left@200`.

### Mouse binds
Settings, Focus & Mouse.
```
<modifiers>+<trigger>=<action>
```
Triggers: `WheelScrollUp`, `WheelScrollDown`, `WheelScrollLeft`, `WheelScrollRight`, `MouseLeft`, `MouseRight`, `MouseMiddle`, `MouseBack`, `MouseForward`.

Examples:
```
Meta+WheelScrollDown=desktop-next@150
Meta+Shift+WheelScrollDown=focus-right
MouseBack+WheelScrollDown=focus-right
```
`@150` is a pause in milliseconds between repeats. A mouse button can be a modifier. If you only press it, it still clicks.

### Animations
Each animation takes one of:
```
off
spring 1 800 0.0001
ease-out-expo 150
cubic-bezier 150 0.2 0.8 0.2 1
```
The spring is damping, stiffness, epsilon. The curve is `linear`, `ease-out-quad`, `ease-out-cubic` or `ease-out-expo`, followed by milliseconds.

### Gradients
For focus ring, border and tab indicator:
```
from=#80c8ff to=#bbddff angle=45
```
Also possible: `relative-to=workspace-view` and `in=oklch longer hue`.

### Window rules
Plain window classes, one per line, can be regular expressions. For `Column width`, write `class=width`:
```
firefox=66.667%
org\.kde\.dolphin=800px
```
The "Rules" box takes a JSON list, like niri's `window-rule`:
```
[{"appId": "^steam$", "title": "Friends List", "tile": false}]
```
Match with `appId`, `title`, `class`, `caption`, `isFloating`, `isActive` and a few more. Set `tile`, `width`, `height`, `maximized`, `fullscreen`, `opacity`, `focusRing`, `border`, `shadow` and others. The last rule that sets a property wins.
