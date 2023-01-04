Airbus cockpit exhibit buttons that are uniform across all modern Airbus aircraft types.
There is a limited number of button types.

![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex1.png?raw=true)
![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex3.png?raw=true)
![Airbus buttons](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ex2.png?raw=true)

They are called Annunciator buttons. There are a few manufacturers of those annunciator buttons and switches.
First design used backlit incandescent lights. Recent design use LED lights.

Older design exhibit glowing and vivid colors, and when not lit, text is sometimes readable.
Newer design use sharp edged texts and signs visible in full sun light.

Cockpitdecks made a special button icon type for Airbus-like buttons and tried to provide older
and more modern styling for your cockpit deck.
This only affect the rendering of the button, not its function.

To create an Airbus Button for a deck key, the following condition must meet:

1. There cannot be any `icon` or `multi-icons` attributes.
1. There must be a structured airbus attribute.

```
  - index: 10
    type: push
    annunciator:
      display:
        text: "AVAIL"
        color: lime
      dual:
        text: "OFF"
        framed: True
        color: white
```

The structured `annunciator ` attribute describes what the button display.

Buttons that are reproduced by this type of rendering are:

1. Larger square (push) buttons with either one or two distinct display parts.
1. Medium rectangular buttons with 3 green LEDs and some text.
1. Smaller rectangular buttons with 3 light yellow LEDs and some text.

Often, the function of the button is displayed above the button.
This is the _label_ of the button.

If the single physical button is used to display 2 independent informations,
they are threated as 2 independent haves of the same button.
The two halves are named `display` and `dual` and behave independently.
Each has its own set of label (or LED if the label is not supplied), font, size, color,
and optional frame around the label.

If the single physical button is used to display a single information,
it is simply called `display` and there is no `dual` attribute.

Colors are limited to a small subset of possibilities (called "aviation colors").
The color of the text label on buttons has a special meaning in the Airbus cockpit and should remain standardized.

Most of the time, each part of the button, `display` and `dual` if present,
is driven by a single dataref that tells whether the button is lit (ON) or not (OFF).

# Summary

![Airbus Button Structure](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/airbus-buttons.png)

# Annunciator, or Annunciator Button

This is a no operation button, only used for display of information.
It is equivalent to Button, or button type `none`, but with Airbus-type rendering.

# Annunciator Push Button

This is equivalent to button type `push`, but with Airbus-type rendering.

# Annunciator Animate

This is equivalent to button type `animate`, but with Airbus-type rendering.
Please note that currently the button is "animated" as a whole.
There is no instance of button that only has `display` or `dual` part animated.
(Although it could easily be programmed.)

# Examples of Annunciator Buttons

## Button Definitions
```
name: Index
buttons:
  - index: 0
    type: annunciator-push
    annunciator:
      size: medium
      display:
        color: lime
        dataref-rpn: 1
      dual:
        text: "FD"
        color: white
        dataref-rpn: 1
  - index: 1
    type: annunciator-push
    label: Small ECAM Button
    label-font: DIN Condensed Bold
    label-size: 17
    annunciator:
      size: small
      display:
        color: (255, 255, 102)
        dataref-rpn: 1
      dual:
        text: "ELEC"
        size: 56
        color: (255, 255, 102)
        dataref-rpn: 1
#    options: single_led
  - index: 2
    type: annunciator-animate
    name: ANIMATE
    annunciator:
      size: full
      display:
        text: "MASTER\nCAUT"
        color: orange
        font: DIN Condensed Black.otf
    dataref-rpn: 0
  - index: 3
    type: annunciator-push
    label: DOT Button
    annunciator:
      size: large
      display:
        color: white
        dataref-rpn: 1
      dual:
        text: "ON"
        color: white
        size: 72
        dataref-rpn: 1
        framed: True
    options: dot
  - index: 4
    type: annunciator-push
    annunciator:
      size: small
      display:
        text: "ON BAT"
        color: darkorange
        font: DIN Condensed Black.otf
        size: 56
        dataref-rpn: 1
  - index: 5
    type: annunciator-push
    annunciator:
      display:
        text: ""
      dual:
        text: "ALIGN"
        color: peachpuff
        size: 64
        font: DIN Condensed Black.otf
        dataref-rpn: 1
  - index: 6
    type: annunciator-push
    label: 1 LED Button
    annunciator:
      size: small
      display:
        color: (255, 255, 102)
        dataref-rpn: 1
      dual:
        text: "ELEC"
        size: 56
        color: (255, 255, 102)
        dataref-rpn: 1
    options: single_led
  - index: 7
    type: annunciator-push
    annunciator:
      display:
        text: "SQUIB"
        size: 56
        color: peachpuff
        dataref-rpn: 1
      dual:
        text: "DISCH"
        size: 60
        color: darkorange
        framed: True
        dataref-rpn: 1
      options: sharp
  - index: 8
    type: annunciator
    name: BATTERY
    annunciator:
      display:
        text: "${dataref-rpn}"
        color: white
        size: 100
        dataref-rpn: 1
        font: Seven Segment
        dataref-rpn: 28.476895
        text-format: "{:02.1f}"
    label: BAT 1
  - index: 9
    type: annunciator-push
    annunciator:
      display:
        text: "AVAIL"
        color: lime
        dataref-rpn: 1
      dual:
        text: "ON"
        framed: True
        color: deepskyblue
  - index: 10
    type: annunciator-push
    annunciator:
      display:
        text: "AVAIL"
        color: lime
      dual:
        text: "ON"
        framed: True
        color: deepskyblue
        dataref-rpn: 1
      options: no_blurr
  - index: 11
    type: annunciator
    annunciator:
      size: full
      color: (200, 200, 200)
      display:
        text: "F-GTAS"
        color: grey
        size: 56
        dataref-rpn: 1
      dual:
        text: "D-AVZE"
        color: grey
        size: 56
        dataref-rpn: 1
  # - index: 11
  #   name: RELOAD
  #   type: reload
  #   icon: RELOAD
  #   label: RELOAD
  #   label-position: ct
```

## Button Rendering

![Airbus Buttons Redenring](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ab-example.png?raw=true)