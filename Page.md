A Page is a collection of button definitions that will be installed and used on the deck at a given moment.
A deck displays one Page of buttons and allow end-users to press them to trigger actions. Actions to be performed a defined in the button definition, together with the appearance of the button on the deck. The appearance of the button is constrained by the ability of the deck: Image icon, LED, colored LED, or sometimes, or, sometimes, no display at all.

## Attributes
A Page contains the following attributes:

```
name: Index
buttons:
  - index: knobTL
    name: FCU Airspeed
    type: knob
    commands:
      - sim/autopilot/airspeed_down
      - sim/autopilot/airspeed_up
    options: dot, nostate
includes: views
fill-empty-keys: true
default-empty-keys-fill-color: (200, 200, 230)
```

### name
Name of the Page. Superceedes the file name.
If no name is given, the name of the page is the page file name (without the yaml extension.)
For a given layout, all pages must have different names, otherwise an error is reported, and the page with the same name is ignored.
### buttons
Mandatory.
A list of button definitions. Please refer to the [[Button]] section for details about button definitions.
### includes
Includes is a list of other pages to include in this page.
Included pages are first merged inside the main page, and then submitted for display and use.
### default-*
Default values to be used at the Page-level for display.
### fill-empty-keys
Fill color of keys without definition.
If no color is uspplied, keys are left as they are, or blackened.

The default value of some attributes (like font, colors, and sizes) if fetched at the Layout level.

# Buttons
The `buttons` attributes contains all ![[button definitions|Button]].

# Default Page
If no Page is found in the Layout folder, Cockpit deck will create a default page which consists of a logo displayed on the deck (if the deck is capable of displaying images).
The first available button will be used to toggle the X-Plane Map On or Off.