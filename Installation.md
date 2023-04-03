As simple as it may appears when working, Cockpitdecks is a complex piece of software that relies on numerous technologies, systems, and interfaces to provide, ultimately, a confortable user experience.

First of all, Cockpitdecks tries to provide a uniform representation of different deck models. Each deck model, from different manufacturers, has its own way of doing things. Different decks are accessed differently, some through basic serial (USB) interfaces, some through application programming interfaces, and some other through existing "protocols" made to talk to devices like HID or MIDI. Some device even allow several methods to be used.

Cockpitdecks uses the appropriate method to hide the complexity of accessing the deck devices, to hide their particularities, at the expense of a complex and modular installation process. Some will use a single device, some other will use more than one, combining different models and brands to suit their needs.

Moreover, there are different possibilities to "talk to X-Plane", either directly by inserting the code directly into X-Plane (as plugins do), or indirectly by communicating with X-Plane through an open network door connection (UDP).

Let us first discover these methods that can be used to "talk to X-Plane".

# Cockpitdecks Mode of Operation
Cockpitdecks can be installed and used in two different, distinct ways. Ways differ by the method used to connect to X-Plane to issue commands and collect information.

The first method of connection uses the network UDP protocol. This offers the advantage that Cockpitdecks and X-Plane do not necessarily need to run on the same computer, as long as both computer are on the same local network.

The second method installs Cockpitdecks as a X-Plane Python plugin and use the python SDK to  connect to X-Plane to issue the same commands, and collect the same information.

The first method of operation is preferred because of the way X-Plane manages threads of execution, however the second method of operation is available too.


![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/setup.png]]

## X-Plane UDP Connection
The first method is connecting Cockpitdecks to X-Plane through X-Plane's UDP ports.
Through UDP ports, X-Plane reports some internal paramater values (called daterefs), and accepts commands to execute.
In this case, Cockpitdecks can run on a separate computer, not necessarily the computer where X-Plane resides. Cockpitdecks will send commands to the computer running X-Plane through UDP, and collect X-Plane datarefs values through UDP as well.

### X-Plane Helper Plugin
Some commands cannot be executed directly through UDP. For exemples, commands that have a start and an end cannot be started or ended though UDP. It is an X-Plane UDP limitation.
To circumvent this, Cockpitdeck provides a small python plugin called the Cockpitdecks Helper plugin, that need to be installed into X-Plane for allow for start and end commands. The Cockpitdecks Helper plugin will execute start and end commands on behalf of the Cockpitdecks application. Cockpitdecks Helper plugin just need to be installed and will provide its services to Cockpitdecks. This plugin does not take any resource, it only adds and removes commands each time an aircraft is loaded.
The Cockpitdecks Helper Plugin works automatically, reads `deckconfig` configuration and creates a pair of (beginCommand, endCommand) for each *long press* command.
Cockpitdecks Helper Plugin is written in the python language. So it needs the [XPPython3](https://xppython3.readthedocs.io/) X-Plane plugin installed. XPPython3 plugin allow for execution of python code inside X-Plane.
The Cockpitdecks Helper plugin is not necessary Cockpitdecks is installed as an X-Plane python plugin.
## X-Plane Plugin
The second method is using Cockpitdecks as a X-Plane plugin.
Cockpitdecks is written in the python language. So to be executed inside X-Plane as a plugin, Cockpitdecks needs the [XPPython3](https://xppython3.readthedocs.io/) X-Plane plugin installed. XPPython3 plugin allow for execution of python code inside X-Plane.

# Cockpitdecks with connection to X-Plane through UDP

## Installation
Cockpitdecks is a regular python application and will run with python 3.10 or newer.
It is recommended to create a virtual environment and run Cockpitdecks from that environement (conda, mamba, venv are all OK). A set of packages need to be installed in that environment before Cockpitdeck can run.

```shell
$ pip install ruamel.yaml pillow avwx-engine scipy pyserial python-rtmidi mido streamdeck
```

### Cockpitdecks Helper Plugin
To execute long press commands, the Cockpitdecks Helper plugin needs to be installed in XPPython3 PythonPlugins folder.

```
... /X-Plane 12/resources/plugins/PythonPlugins/PI_decks_helper.py
```

## Usage
To start Cockpitdecks, use the `cockpitdecks_udp_start.py` script by supplying the X-Plane aircraft folder where deck confit resides. Start the python script and supply the folder name where `deckconfig` folder resides.

```sh
$ python cockpitdecks_udp_start.py "/Applications/X-Plane 12/Aircraft/Extra Aircraft/Toliss A321"
```

Cockpitdecks will look for `deckconfig` folder in that folder and start.

It will repetitively try to connect to X-Plane. If it fails to connect, it infinitely tries again until it succeeds. If not connected, decks will load but no command will be issued to X-Plane and no data will come from X-Plane to update deck statuses.
When Cocpiktdecks successfully connects to X-Plane, it *reloads* all pages to reflect the state of the aircraft on the decks.
If Cockpitdecks fails to connect to X-Plane or notices it does no longer receive dataref values from X-Plane, it will again repetitively try to connect toit until it succeeds.

# Cockpitdecks as a XPPython3 Plugin («SDK»)

## Installation

Cockpitdecks X-Plane Plugin must be installed in XPPython3 plugin folder:

```
... /X-Plane 12/resources/plugins/PythonPlugins/PI_decks.py
... /X-Plane 12/resources/plugins/PythonPlugins/decks/
```

It is then necessary to use XPPython3 Plugin to (pip) install a few python packages:

```
ruamel.yaml pillow avwx-engine scipy pyserial python-rtmidi mido streamdeck
```

XPPython3 scripts should be reloaded and plugin will start.

The plugin starts by looking at the existence of a `deckconfig` folder in the folder of the aircraft currently being used, if any. If such a folder is found, Cockpitdeck will load decks and start.
If the user changes aircraft, Cockpitdecks will change decks accordingly.
If no `deckconfig` folder is found, Cockpitdecks will display a logo image on each deck that is capable of displaying images. The first key available is used to toggle the X-Plane Map display. (This is the *default* deck.)

In this case, the Cockpitdecks Plugin Helper is not necessary.

# Troubleshooting

To report an issue with Cockpitdecks, you should always include the `XPPython3.log` file created in the X-Plane folder.

The level of information produced in the file is controlled by the logging level parameter. (info=some information and warnings, debug=a lot of information for debugging purpose, your XPPython3.log file may grow quite large.) The parameter is available at the global plugin level (the entire plugin will report all messages), or can be set at a Cockpitdecks internal module level to pin point issues.