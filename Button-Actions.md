Buttons can perform a variety of actions depending on their options.

Most of the time, the action is the name of a X-Plane command.

We islated the following different types of buttons:

1. Push buttons.
1. Knobs that can be turned (clockwise, counter-clockwise) and sometimes pushed as well.
1. Sliders or cursor that can be moved up and down.

# Push Button

## Single Command Push Button

A single command Push button execute the command each time it is pressed.
Nothing is performed when it is released.

## Dual (Command) Button

A Dual Command button executes alternatively 2 commands when it is pressed.
It can be used for example to simulate push / pull commands.
Nothing is performed when it is released.

## UpDown Button

An UpDown button executes one command when its internal counter value increases
and another command when its internal counter decreases.

The internal counter can cycle in two manners:

1. Linear: 0-1-2-3-0-1-2-3-0-1 ...
1. Bounce: 0-1-2-3-2-1-0-1-2-3-2 ...

## Long Press Button

A Long Press Button executes a single command while it is pressed and maintained pressed.
A Long Press Button initiate a BeginCommand when the button is pressed, and a EndCommad when it is released.

Please refer to the X-Plane SDK for explanations on those commands.

Please also note that the execution of Long Press Command through UDP requires a small XPPython plugin
(provided with cockpitdecks) to be installed.

# Knob

### Dual Option

## Push / Pull Knob

## Turn or Press-Turn-Release Knob

# Slider

## Virtual Sliders

## Sliders

