A Page is a collection of [Button](https://github.com/devleaks/streamdecks/wiki/Button)s that represent the keys of a deck device.

A Page is a YAML-formatted file wthat contains a list of Button configurations.

A deck can have more than one page.
It is possible to assign a button to switch to another Page with different buttons.

Buttons on a page have an index, a value that designate a very precise key on the device.

A Page has a name and is designated by that name. A Page's name should be unique for a given Layout.

A Page also contains optional "page-level" attributes such as the overall color of icons or labels,
or whether to fill unassigned icons with a placeholder image or not.