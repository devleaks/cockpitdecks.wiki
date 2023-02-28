The value of a button can be computed from data coming either from X-Plane (through dataref values) and/or from the button's internal state values.
Ultimately, the value of a button need to be a single value. To combinable multiple values into a single one, Cockpitdecks provides the `formula` attribute.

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

# Expression
The *formula* for computation is expressed in *Reverse Polish Notation*.
The result of the formula is a *numeric value* (float value that can be rounded to an integer if necessary.)

# Variable Substitution
In formula:
- `${dataref-path}` is replaced by the scalar value of the dataref pointed by `dataref-path`. Example: `${sim/aircraft/fuel/tankleft}`.
- `${state:name}` is replaced by the scalar value of the (current) button' state variable named `name`. Names of available state variables depend on the activation; each activation lists internal state variables made available through the button' state. Example: `${state:activation_count}`.
- ~~`${button:cockpit-name:deck-name:page-name:button-name:button-variable-name}`:  Substitute de given button name by its value. Example:  `${button:Airbus A321:sd-xl:efis:apu:status:activation_count}` . If no button variable name is given, the current value of the button is returned.~~

In all case, if the value is not found, it is replaced by None, which translate into 0 (zero) in formula (to prevent the formula from failing to compute).

# Reverse Polish Expression

The following operator have been added:

- `%`: Pushes reminder of division of last two elements, modulo.
- `floor`: Round element to smaller interger value.
- `ceil`: Round element to larger interger value.
- `round`: Last element rounded to closest integer value.
- `abs`: Absolute value of last element
- `chs`: Change sign of last element
- `eq`: Test for equality of last two elements. Pushes 1 for True, 0 for False on the stack.

