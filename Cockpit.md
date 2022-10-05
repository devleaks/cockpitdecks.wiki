The Cockpit is the "top-level" container object that contains all decks usable by X-Plane.

When the pilot selects an aircraft, Cockpit will locate deck configurations
for each device in the aicraft folders and renders the selected Pages and Buttons on the decks
for each deck available.

Cockpit also contains global configuration and options and orchestrate all decks.

In addition to global parameters, Cockpit contain all individual
- [Streamdeck](https://github.com/devleaks/streamdecks/wiki/Streamdeck)s
- [Loupedeck](https://github.com/devleaks/streamdecks/wiki/Loupedeck)s
- [XTouchMini](https://github.com/devleaks/streamdecks/wiki/XTouchMini)s

Each of these devices perform actions when their buttons, knobs, or sliders are activated.
The action they perform is supplied in [Layout Folder](https://github.com/devleaks/streamdecks/wiki/Layout-(Folder))s.

The Cockpit also contains an [XPlane](https://github.com/devleaks/streamdecks/wiki/XPlane) entity responsible
for performing actions in XPlane. There are currently 2 versions of XPlane:

1. XPlaneUDP performs actions through the UDP port of XPlane. In this case, Cockpit can run on a remote computer.
1. XPlaneSDK performs actions thought X-Plane SDK and must, therefore be installed as a XPPython3 plugin.
