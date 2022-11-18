A Page describe a collection of Buttons,
how they are arranged on the deck device, and what action they perform when activated.

A Page is a YAML-formatted file that contains a list of [Button](https://github.com/devleaks/streamdecks/wiki/Button) configurations.

A deck can have more than one page.
It is possible to assign a button to switch to another Page with different buttons.

Buttons on a page have an index, a value that designate a very precise key on the device.

A Page has a name and is designated by that name. A Page's name should be unique for a given Layout.

A Page also contains optional "page-level" attributes such as the overall color of icons or labels,
or whether to fill unassigned icons with a placeholder image or not.