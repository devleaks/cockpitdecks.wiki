Airbus cockpit exhibit buttons that are uniform across all modern aircraft types.
There is a limited number of button types.
So Cockpitdecks made a special button icon type for Airbus-like buttons.
This only affect the rendering of the button, not its function.

To create an Airbus Button for a deck key, the following condition must meet:

1. There cannot be any `icon` or `icons` attributes.
1. There must be a structured airbus attribute.

```
  - index: 10
    type: push
    airbus:
      title:
        text: PURPOSE
      display:
        text: "AVAIL"
        color: lime
      dual:
        text: "OFF"
        framed: True
        color: white
      options: no_blurr
```
