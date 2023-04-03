A Button can have 0, 1, or more than one value in the special case of ![[annunciators|Annunciator]] or side buttons. Activations and Representations of the button knows how to manage the different values.

Each value of a button is None or a numeric value (floating point number). If a button has several values, its value is a list of individual values, each individual value being a number.

A button builds its representation from its *value*. The *value* of the button is computed from one or more dataref value returned by X-Plane and/or from some internal status variable values.

# Value Sources
A Button can get its value from the following attributes:
1. A single X-Plane *Dataref*
2. A *formula* that combines both dataref values and/or button internal state values

## X-Plane Dataref
A «dataref» is the name of a value used by the X-Plane simulator.
The value can be a string, integer, or float value, either a single value or an array of (same type of) values A dataref has a name to access it. Names are organized in a folder-like structure (namespace using `/` separator). Some datarefs are read-only, some other can be written and modified by developers.

#### Examples
| Dataref name                       |Value| Description                                                                     |
| ---                                |---| ---                                                                             |
| sim/cockpit/misc/barometer_setting | Float |Value of the atmospheric pressure at the aircraft location in inches of mercury |

There are thousands of datarefs in a running instance of X-Plane. Datarefs drive everything in the simulator.

Cockpitdecks allows you to fetch those dataref values through the UDP protocol or directly through the plugin. We can then use those values to determine what needs to be displayed on decks we control. We can either use an image that represent the dataref value, to reflect a state for example, or we can display the value of the dataref directly.

Th explore datarefs, there is a handy X-Plane plugin called [DataRefTool](https://datareftool.com).

## Internal Button (Activation) Value
When a button cannot fetch its representation from X-Plane, it is possible to use internal variables made available through the button *state*. Each button maintain its state, a few internal variables, that can be accessed in formula.
State variables made available are listed in the [[Button Activation]] page.
The value of the button can then be either a list of (name, value) pairs, or a single value.

# Value Normalisation
The raw value acquired from a source may not be usable by a button representation. Before a raw value can be used by a representation, it needs *normalisation*. The normlaisation of a value is the process of transforming the (raw) value from the datarefs or formula in values usable for representation.

#### Examples of Normalisation Need
- a LED can can be turned On or Off need to receive a boolean value, On or Off as an indicator to light the LED or not, while the formula combining datarefs might return a float value.
- a switch that can have 5 different positions must receive a value between 1 and 5 to determine which position to represent. Not 0, not 6, which are invalid values for its representation.

# Button with No Value
Some button may not maintain any state or use any value. Example of such button are simple press button with no feedback mean.

# Single Dataref Value
The value of the button is determined by a single dataref value.
## Binary Value
In its simple form, the value of a button is deduced from the value of a single dataref. If the value of the dataref is zero, the representation is OFF, otherwise, it is ON.

```
    dataref: sim/cockpit/autopilot/airspeed_is_mach
    multi-icons:
      - SWITCH_ROUND_TOP
      - SWITCH_ROUND_BOT
```

The first icon of the multi-icons attribute is used when OFF, the second when ON. A special dedicated `icon-off` can be used for Off value.

## Continuous Range Value
The status of a button is deduced from the value of either a single dataref, or a formula expression.

Ranges are used as buckets to determine in which range/bucket the value falls. Then, the number index of the range, starting with 0, is used to determine which icon to display.
There must be a matching number of ranges and icons.

```
    multi-icons:
      - ICON_S
      - ICON_M
      - ICON_L
```

# Combining Multiple Values: Formula
A Representation is driven by a *single final value*. However, it is possible to compute that final value form a list of dataref values and mathematical operations. This is done through a `formula` attribute. The formula is written in [Reverse Polish Notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation), a method to write and execute operations on values. Since a formula allows for value transformation, a formula should always produce a value that is directly usable by a representation. The value of a button can be computed from data coming either from X-Plane (through dataref values) and/or from the button's internal state values.

Examples of `formula`:

```
	# Simple math (in reverse polish notation):
	formula: ${AirbusFBW/OHPLightsATA34[8]} 2 * floor

	# Constant 1; always 1; always True or On
	formula: 1

	formula: ${sim/cockpit2/switches/avionics_power_on} 1 - abs

	# Formula used for display of a value
	formula: ${sim/cockpit/misc/barometer_setting} 33.8639 *
    text: ${formula}
    text-format: "{: 4.0f}"

	# The following two lines are equivalent; they both return the same value
	formula: ${sim/cockpit/autopilot/vertical_velocity}	
	dataref: sim/cockpit/autopilot/vertical_velocity

```

Only one formula attribute can be used for a button or a annunciator part.

## Expression
The *formula* for computation is expressed in *Reverse Polish Notation*.
The result of the formula is a *numeric value* (float value that can be rounded to an integer if necessary.)

It is intimidating at first to write RPN formula, but once a user get use to it, it actually is equaly easy to write RPN formula and formula with parenthesis.
In a nutshell, rather than writing
`(8 / 2) + (4 × 5)`
in RPN, we write
`8 2 / 4 5 * +`
We place the value we act upon first, then the operation we perform on those values.
`
### Operators
The following operator have been added:
- `%`: Pushes reminder of division of last two elements, modulo.
- `floor`: Round element to smaller interger value.
- `ceil`: Round element to larger interger value.
- `round`: Last element rounded to closest integer value.
- `roundn`: Element rounded to last element of stack (forced to interger):
  `1.2345 2 roundn => 1.23`
- `abs`: Absolute value of last element
- `chs`: Change sign of last element
- `eq`: Test for equality of last two elements. Pushes 1 for True, 0 for False on the stack.

## Variable Substitution
In formula:
- `${dataref-path}` is replaced by the scalar value (converted to float) of the dataref pointed by `dataref-path`. Example: `${sim/aircraft/fuel/tankleft}`.
- `${state:name}` is replaced by the scalar value of the (current) button' state variable named `name`. Names of available state variables depend on the activation; each activation lists internal state variables made available through the button' state. Example: `${state:activation_count}`.
- ~~`${button:cockpit-name:deck-name:page-name:button-name:button-variable-name}`:  Substitute de given button name by its value. Example:  `${button:Airbus A321:sd-xl:efis:apu:status:activation_count}` . If no button variable name is given, the current value of the button is returned.~~

In all case, if the value is not found, it is replaced by None, which translate into 0 (zero) in formula (to prevent the formula from failing to compute).

The following formula determine the final status On(=1) or Off(=0) from the number of times a button was pressed:
```
formula: ${state:activation_count} 2 %
```


# Cross Button Values

> [!WARNING]
> Currently unavailable due to circular update handling.

Idea:
```
formula: ${button:A321/SdXL/main/overhead/external_power:button_value} 1 - abs
```

Universal button accessor: `button:Cockpit/Deck/Layout/Page/Button:attribute`

(Can currently be achived through existing datarefs. One button writes the dataref, the other button reads the dataref.)

# Multiple Button Values
In case a button has multiple values, each value comes from a part of the button. Each part of the button is independant of other parts of the same button. Each part maintains its single value.
All part values are aggregated into either a *dictionary* of values or an *array* of values that is made available at the button level.
For example, Annunciator, or Side representation, have more than one individual values that are fetched and maintained to provide a single table (or array) of individual values.

# Button Initial Value
A Button can force its first, initial value to set its startup or original state.

```
	initial-value: 2
```

This value is assigned as the button's current value on startup.
In case of a Button with multiple values, each value has a independant `initial-value` attribute.
