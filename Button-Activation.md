In the definition of the button, the `type` attribute determine what the button will do.
For a given button on a deck, the action that the button will be able to carry over is limited to a set of valid types. A push button is not capable of rotations of an encoder.

# No Activation
`type: none`
Button with no activation are button used for [[display purpose only|Representation-Only Buttons]].

## Status
In spite of having no activation, the button maintain an internal state.
`activation_count`
`last_activated`
`initial_value`
`previous_value`
`current_value`
`guarded`

# LoadPage
`type: page`
When the button is press, a deck will load a page.

## Attributes
`page`
Mandatory. Name of the page to load.
`remote_deck`
Optional. If present, will load the page on the target deck.

## Status
`page`: page that is currently displayed.

# Reload
`type: reload`
No option. Provoke the reload of all decks from initialisation.
The procedure first gracefull terminates the current setup, and then reloads the new one.
If a page different than the home page was currently loaded, the process will try to reload the same page if available.
(Please note that reloading decks is a complex process, since it involves the reset of all devices, reloading all configurations, and displaying pages as they used to be, if still present. The button that triggered the Reload will be distroyed in the process, and re-created if necessary.)

# Inspect
`type: inspect`
No option. Provoke the output of information for all buttons of all pages or all decks.
Mainly for development purpose.

## Attributes
`what`
Optional. A keyword that indicates what should be inspected when the button is pressed. Default value is `status`. Possible values are:
- `status`: display all cockpit, decks, pages, button statuses.
- `threads`: list all running threads.
- `value`: display button values.

# Stop
`type: stop`
No option. Gracefully terminates the current setup.

# Push
`type: push`
Push button.

## Attributes
`command`
X-Plane command that is executed each time the button is pressed.

# Longpress
`type: longpress`
Push button that will carry the command as long as the button will remain pressed.

## Attributes
`command`
X-Plane command that is executed while the button is pressed.
X-Plane will issue a `beginCommand` when the button is pressed and a `endCommand` when released.
Please note that the USA of longpress command needs the addition of a little plugin to circumvent X-Plane UDP limitations.

# OnOff
`type: onoff`
Push button.

## Attributes
`commands`
X-Plane commands that are executed alternatively.
`set-dataref`
Optional dataref to set On(=1) or Off (=0).

# UpDown
`type: updown`
Cycle Up and Down button.

## Attributes
`commands`
X-Plane command that are executed when pushes increase value, and when descrease value.
`stops=3`
Number of stop values. For example: Stops=3 will give 0-1-2-1-0 cycles, with 3 stops 0, 1, and 2.
`initial-value`
If an initial value is supplied, it's sign indicated how the value will evolve.
For example, if the initial value is 1, the next value will be 2 (go up). If the initial value is -1, the initial value will be set to 1, but the next value will be zero (go down).
`set-dataref`
Optional dataref to set the value of the current stop.

# Encoder
`Type: encoder`
An Encoder is a rotating knob or dial with *steps*. Steps are often materialised by a little sound or a slight resistance in the rotation.

## Attributes
`commands`
An Encoder has two commands, one that is executed for each step while turning clockwise, and one for each step when turning counter-clockwise.

## Status
`rotation_clockwise`: number of times/clicks the encoder was turned clockwise.
`rotation_counterclockwise`: same.

# EncoderPush
`type: encoder-push`
An EncoderPush is the combination of an Encoder and a push button.

## Attributes
`commands`
An EncoderPush has 3 commands:
1. First command gets executed when it is pushed
2. Second command gets executed when encoder is turned clockwise
3. Third command gets executed when encoder is turned counterclockwise

# EncoderOnOff
`type: encoder-push`
An EncoderPush is the combination of an Encoder and an OnOff button.

## Attributes
`commands`
An EncoderPush has 4 commands:
1. First command gets executed when it is OFF, to turn it ON
2. Second command gets executed when it is ON, to turn it OFF
3. Third command gets executed when encoder is turned clockwise
4. Fourth command gets executed when encoder is turned counterclockwise

# EncoderLongPush
`commands`
An EncoderLongPush has 4 commands:
1. First command  gets executed when encoder is turned clockwise
2. Second command gets executed when encoder is turned counterclockwise
3. Third command gets executed when encoder is turned clockwise *and pushed*
4. Fourth command gets executed when encoder is turned counterclockwise *and pushed*

# EncoderValue
`type: encoder-push`
An EncoderValue is an Encoder that increases or decrease an internal value each time it is rotated clockwise or counterclockwise. The value can be written to an X-Plane dataref or used for other pruposes.

## Attributes
`initial-value`
Initial value.
`step`
Amount of value increase or decrease.
`formula`
Optional. Formula to transform the `${button-value}` before it is sent to the dataref.
`set-dataref`
Optional dataref to set to the value of the computed value.

**TODO: Also: step, min, max**

# Slider
`type: slider`
A Slider is a one dimensional cursor that produces a continuous value within a range. The value can be written to an X-Plane dataref, directly, or after a computation.

## Attributes
`set-dataref`
Optional. Dataref to write the value to, if present.
`formula`
Optional. Formula to transform the `${button-value}` (value produced by the slider) before it is sent to the dataref.

# Swipe
`type: swipe`
A Swipe is a 2 dimensional movement of a finger on a surface. The event produced consists of the start and end positions of the finger relative to the surface (x, y) and timing information (time stamp).
(Currently not used.)

The Swipe event has no attribute.

## Status
The event of a swipe is complex. The entire event is available as `last_event`.
The event has the following structure:

```yaml
ts_start:
ts_end:
pos_start:
pos_end:
```


# Activation Validity
Each Activation has a `is_valid()` method that checks whether all necessary attributes or parameters are available to it.
Each Activation also has a `inspect()` method that displays and explains what it does. The keyword for displaying activation is `what`.