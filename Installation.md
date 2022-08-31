The archive file contains 2 folders: The plugin itself and a folder containing sample configuration files.
1. plugin
1. sample

Streamdecks is a XPPython plugin.
So we first need to install XPPython and get it working.

Second, you need the hidapi library installed. This installation depends on your operating system.
Please head to hidapi to see how you install it.

On MacOS, use brew to install package hidapi. That's it.
Mke sure your XPPython environment has access to the library.

When the XPPython is working, use it to install python packages required by streamdecks.
Install packages `streamdeck` and `pil`.

Install the *content* of the plugin folder in the XPPlugins folder.

Copy the sample folder esdconfig in `sample/Cessna 172SP/esdconfig` into the aicraft folder of the Cessna 172SP (typically `X-Plane 11/Aircraft/Laminar Research/Cessna 172SP`)

Reload the XPPython plugins.

If the Cessna 172SP is loaded in the simulator, you should see a simple, sample deck.
Otherwise, a default deck with a X-Plane logo should show up on your device.
In this case, the only button that is defined is a corner button (normally the top left button).
That button can be used to toggle X-Plane map on or off.
