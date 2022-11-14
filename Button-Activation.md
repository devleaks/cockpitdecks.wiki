Buttons can perform a variety of actions depending on their options.

Most of the time, the action is the name of a X-Plane command.

We identified the following different types of buttons:

1. Push buttons.
1. Knobs that can be turned (clockwise, counter-clockwise) and sometimes pushed as well.
1. Sliders or cursor that can be moved up and down.

A deck device sends an event
1. when a button is pressed (state is true),
1. when a button is released (state is false),
1. when a knob is turned clockwise,
1. when a knob is turned counter clockwise.

To interface with X-Plane, we have the following hooks:
1. Execute a command "once",
1. Execute a command when a button is pressed and maintained pressed,
1. Write datarefs values to reflect actions by the user,
1. Read datarefs values to change the appearance of a button.

The `command` attribute of the button configuration defines what Cockpitdeck will ask X-Plane
to do when a button is pressed, touched, or turned.


# The `activate` Function

When a button is pushed, turned, or otherwise activated, the procedure `activate` is called
with parameters that model the interaction with the button.

The interaction with the button is modeled as follow:
1. When a button is pushed, the activation is 1,
1. When a button is released, the activation is 0,
1. When a knob is turned counter-clockwise, the activation is 2,
1. When a knob is turned clockwise, the activation is 3,
1. When a slider or cursor is moved, the activation is not an integer value but a whole dict with initial and final values.

Here is an example of such a slider/touch/cursor event (in this case, a 2-D swipe event on a Loupedeck device:
```
{
    'begin_key': 'left',
    'begin_x': 26,
    'begin_y': 58,
    'end_key': 'left',
    'end_x': 29,
    'end_y': 191,
    'diff_x': 3,
    'diff_y': 133,
    'same_key': True
}
```

# Push Button

## No Action Button

A button is the association of a action and a representation.
However, sometimes, it is advisable to use a button for representation only.
Pressing the button has no action at all.

This is the simplest, basic form of a Button. No action, just a representation.

```
button:
    index: 4
    type: none
    label: Hello, world!
```

## Single Command Push Button

A single command Push button execute the command each time it is pressed.
Nothing is performed when it is released.

Please note that this wiki page only enumerates button types
as how they can be used to perform actions.

Another page enumerates how and what buttons can display,
how they can be rendered on the deck device.
The two functions are not necessarily related or connected.

## Dual (Command) Button

A Dual Command button executes alternatively 2 commands when it is pressed.
It can be used for example to simulate push / pull commands.
Nothing is performed when it is released.

## Long Press Button

A Long Press Button executes a single command while it is pressed and continue executing the same command while it is maintained pressed.
A Long Press Button initiate a BeginCommand when the button is pressed, and a EndCommad when it is released.
Please refer to the X-Plane SDK for explanations on those command behaviors.

Please note that the execution of Long Press Command through UDP requires a small XPPython plugin
(provided with cockpitdecks) to be installed to "relay" the execution of long press commands.

## UpDown Button

An UpDown button executes one command when its internal counter value increases
and another command when its internal counter decreases.

The internal counter can cycle in two manners:

1. Linear: 0-1-2-3-0-1-2-3-0-1 ... (in which case the same, unique command is executed over and ver again)
1. Bounce: 0-1-2-3-2-1-0-1-2-3-2 ... (in which case, a first command is executed when index increases, and
   another command is executed when the index decreases.

# Knob

Knob buttons have one or more behavior than can possibly be combined:
1. They can be turned, left or right.
1. They sometimes can be pushed like Push Buttons.

The Push action can be used to generate more command handling behaviors.

Knobs can be used in two different ways:
1. They can be used through commands: A command is executed each time the button is turned by a small amount.
1. THey can be used directly to "drive" a value that increases or decreases when turned,
   and the value can be used directly to either trigger somme commands
   or to be wrtten directly in a X-Plane Dataref.

## Knob Button

In its simplest form, a Knob button has 2 behavior handled separately.
1. Rotations left or right trigger the execution of 2 different commands,
1. Pression on the button trigger the executuin of 1 or 2 other commands, very much like simple Push Buttons.

However, it is possible to combine the two behaviors to create more types of command handling.

## Push / Pull Knob

Each push on the Knob simulates alternative push and pull actions on the Knob.
Then, depending on the interal state of the Knob (pushed or pulled), different commands can be executed.
In this case, 4 different commands can be executed by turing the Knob,
and optionally two additional commands when the button is pushed or pulled.

## Turn or Press-Turn-Release Knob

Each Knob can either be rotated without further action (2 possible commands),
or can be rotated when it is pushed (2 supplemntary commands).
In this case, 4 different commands can be executed by turing the Knob and pushing it while turning it.

# Slider

## Virtual Sliders

A virtual slider is a slider whose value is deduced from contacts with the device.
For example, the Loupedeck Device generates touch and swipe events when touched on its surface.
It is possible to transform those swipe events into linear cursor mouvements (in width and/or height movements)
and be interpreted as such.

## Sliders

A Slider is a button that has a value between a minimal and a maximal value depending on its position.
Moving the slider in one directing increases its value, while moving it in the opposite direction decreases it.
