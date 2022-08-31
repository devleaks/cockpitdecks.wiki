A Page is a collection of [Button](https://github.com/devleaks/streamdecks/wiki/Button)s that represent the keys of a Stream Deck device.
A Page is a YAML-formatted file wthat mainly contains a list of Button configurations.

A Streamdeck can have more than one page and it is possible to assign a button to change to another Page of different buttons.

Buttons on a page have an index, a integer value between 0 and the maximum number of keys available on the Stream Deck device.
Currently, Elgato Stream Deck devices have 6, 15 or 32 keys.

A Page has a name and is designated by that name that should be unique in the Layout.