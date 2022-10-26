A Page is a collection of [Button](https://github.com/devleaks/streamdecks/wiki/Button)s that represent the keys of a deck device.
A Page is a YAML-formatted file wthat mainly contains a list of Button configurations.

A deck can have more than one page and it is possible to assign a button to change to another Page of different buttons.

Buttons on a page have an index, a value that designate a key on the device.

A Page has a name and is designated by that name that should be unique in the Layout.
A Page can also contain optional "page-level" attributes such as the overall color of icons
or whether to fill unassigned icons with a placeholder or not.