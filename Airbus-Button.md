Airbus cockpit exhibit buttons that are uniform across all modern Airbus aircraft types.
There is a limited number of button types.

![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex1.png?raw=true)
![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex3.png?raw=true)
![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex2.png?raw=true)

So Cockpitdecks made a special button icon type for Airbus-like buttons.

This only affect the rendering of the button, not its function.

To create an Airbus Button for a deck key, the following condition must meet:

1. There cannot be any `icon` or `multi-icons` attributes.
1. There must be a structured airbus attribute.

```
  - index: 10
    type: push
    airbus:
      display:
        text: "AVAIL"
        color: lime
      dual:
        text: "OFF"
        framed: True
        color: white
```

The structured `airbus` attribute describes what the button display.

Buttons that are reproduced by this type of rendering are:

1. Larger square (push) buttons with either one or two distinct display parts.
1. Medium rectangular buttons with 3 green LEDs and some text.
1. Smaller rectangular buttons with 3 light yellow LEDs and some text.

Often, the function of the button is displayed above the button.
This is the label of the button.

If the single physical button is used to display 2 independent informations,
they are threated as 2 independent haves of the same button.
The two halves are named `display` and `dual` and behave independently.
Each has its own set of label (or LED if the label is not supplied), font, size, color,
and optional frame around the label.

If the single physical button is used to display a single information,
it is simply called `display` and there is no `dual` attribute.

Colors are limited to a small subset of possibilities.
The color of the text label on buttons has a special meaning in the Airbus cockpit and should remain standardized.

Most of the time, each part of the button, `display` and `dual` if present,
is driven by a single dataref that tells whether the button is lit (ON) or not (OFF).

# Summary

![Airbus Button Structure](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/airbus-buttons.png)

# Aibus, or Airbus Button

This is a no operation button, only used for display of information.
It is equivalent to Button, or button type `none`, but with Airbus-type rendering.

# Airbus Push Button

This is equivalent to button type `push`, but with Airbus-type rendering.

# Airbus Animate

This is equivalent to button type `animate`, but with Airbus-type rendering.
Please note that currently the button is "animated" as a whole.
There is no instance of button that only has `display` or `dual` part animated.
(Although it could easily be programmed.)
