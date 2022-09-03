Streamdecks comes in two flavors.
Favors differs by the way they hook, by the way they communicate with X-Plane to send commands and receive notification of changes.


## UDP 

Streamdecks can connect to X-Plane from any computer equiped with one or more Elgato Stream Deck devices.
Streamdecks can remotely connect to X-Plane.

Currently, Streamdecks usage through UDP suffers from two limitation:
1. It is not possible to execute a command that requires to hold the button pressed.
1. It is not possible to know which aircraft is currently used and/or changed.
   So each time the user changes aircraft, she or he has to restart Streamdecks.

If you enabled X-Plane Dicovery Beacon on the local network, no configuration is required.
Streamdecks will locate a running instance of X-Plane and connect to it.
(There might be issues if you have more than one instance of X-Plane running...)

Streamdecks will not start if no running instance of X-Plane is found.
SO you have to start it after you started X-Plane.


## X-Plane SDK

Streamdecks can also run as a regular XPPython3 plugin.
In this case, Streamdecks will work autmomagically, changing decks as the user changes aircraft.