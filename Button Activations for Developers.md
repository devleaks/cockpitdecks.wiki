Cockpitdecks offers a few special buttons with functions normally not called in regular use.

# ButtonReload
Terminates all decks and reloads them from start.

# ButtonStop
Gracefully stops all decks and terminates Cockpitdecks.

# ButtonInspect
Produces a report for the entire cockpit, one report per deck, with current page, and all buttons on the current page, with button internal state and values.

Inspection always starts at the Cockpit level, and travels down to Decks, Pages, and Buttons.
Some inspection terminates earlier in the drill down. For example, `threads` inspection stops at the Deck level.

## Attribute
Button Inspect has one attribute
`what`
The value of the `what` attribute determine what is displayed when activated.

### What Attribute Values
`threads`: list Cockpitdeck and deck threads currently running.
`datarefs`: list datarefs and values (the page containing the buttons need to be loaded first before it can display values).
`datarefs-listener`: List all datarefs and which buttons (listeners) are using the dataref.
`status`: list internal variables and statuses of each button.
`valid`: check button validity and report invalid status.
`desc`: print a description of what each button does, both for activation and representation.

