A Cockpitdeck Layout reprensents a set of Pages.
Each Page describe how buttons are arranged on the deck device for that Page
and what action will be performed when buttons are activated.

A Layout is a file system folder that contains [Page](https://github.com/devleaks/streamdecks/wiki/Page)s
for a given deck.

Cockpitdeck manages different models of decks (Streamdecks, loupedecks, X-Touch Minis...).
Each model has its own particularities, 
Pages will be different on each deck, because the number of keys, knobs and buttons is different on each device model.

A Layout is a particular set of Pages for a given deck and aircraft.

For example, for a given aircraft, it is possible to have a set of Pages for a Stream Deck with 15 buttons,
and a different set of Pages for the same aircraft, for the same actions, but for a deck that has 32 keys.
Buttons will be laid out differently on each deck.

Each deck device connected to X-Plane will have a Layout assigned to it that will drive
what it shows on each individual key and what each press on a key will do.

If no Layout is provided for a deck, a default page is loaded.