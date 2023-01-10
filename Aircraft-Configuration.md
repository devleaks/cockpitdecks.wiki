For a given aircraft used in X-Plane, Cockpitdecks will try to locate a folder named `deckconfig` in the X-Plane aircraft folder.
If it finds such a folder, it will load its configuration and the configuration of all decks from that folder.

The `deckconfig` folder [contains](https://github.com/devleaks/streamdecks/wiki/Streamdecks-Reference#directory-structure):
1. A [global option file named](https://github.com/devleaks/cockpitdecks/wiki/Cockpitdecks-Reference#configuration-file) named `config.yaml`
1. A folder `icons` containing all image icons
1. An optional folder `fonts` containing all additional (custom) fonts to display texts on buttons
1. One or more folders for each deck configuration, called a Layout folder.
1. An optional `resources` folder for miscellanous resources
1. A `docs` folder for documentation and notes.

