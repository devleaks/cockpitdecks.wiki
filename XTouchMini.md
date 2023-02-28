XTouchMini entity represent a Behringer Midi deck.

The deck has two layers of buttons. Each layer has
- 8 rotating knobs that can be pushed, decorated by 11 leds each
- 16 push button that can be illuminated.
- 1 vertical slider

There are also device specific buttons and LED to
- Change layer (or Page)
- Notify of Makie mode usage (cannot be customized.)


# Encoders

XTouch Mini Encode can be used as knobs and as button.
Special encoding modes are using both the rotation of the knob and its push status.


## Encoder LEDs

Each encoder is surrounded by 11 LEDs that can be lit in different "modes".

![XTouch Encode LED Modes](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/led-modes.png?raw=true)


# Buttons

XTouch Mini buttons can be used as regular buttons.

A regular button should not be assigned a Page change since there is no way to indicate which page it is using.

Special, dedicated Page buttons (called LAYERS) should be used to change between at most 2 pages of encoder and button functions.

## Button LED

Each button is a LED can be be ON, OFF, or BLINKING.
