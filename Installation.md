# Cockpitdecks Mode of Operation
Cockpitdecks can be installed and used in two different, distinct ways. Ways differ by the method used to connect to X-Plane to issue commands and collects information.
The first method of connection uses the network UDP protocol. This offers the advantage that Cockpitdecks and X-Plane do not need to run on the same computer, as long as both computer are on the same local network.
The second method installs Cockpitdecks as a X-Plane Python plugin and use the python SDK to  connect to X-Plane to issue the same commands, and collect the same information.
The first method of operation is preferred because of the way X-Plane manages threads of execution, however the second method of operation is available too.


![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/setup.png]]

## X-Plane UDP Connection
The first method is connecting Cockpitdecks to X-Plane through X-Plane's UDP ports.
Through UDP ports, X-Plane produces some internal paramater values (called daterefs), and accepts commands to execute.
In this case, Cockpitdecks can run on a separate computer, not necessarily the computer where X-Plane resides. Cockpitdecks will send commands to the computer running X-Plane through UDP, and collect X-Plane datarefs values through UDP as well.

### X-Plane Helper Plugin
Some commands cannot be executed directly through UDP. For exemples, commands that have a start and an end cannot be started or ended though UDP. It is an X-Plane UDP limitation.
To circumvent this, Cockpitdeck provides a small python plugin called the Cockpitdecks Helper plugin, that need to be installed into X-Plane for allow for start and end commands. The Cockpitdecks Helper plugin will execute start and end commands on behalf of the Cockpitdecks application. Cockpitdecks Helper plugin just need to be installed and will provide its services to Cockpitdecks. This plugin does not take any resource, it only adds and removes commands each time an aircraft is loaded.
The Cockpitdecks Helper Plugin works automatically, reads `deckconfig` configuration and creates a pair of (beginCommand, endCommand) for each *long press* command.

## X-Plane Plugin
The second method is using Cockpitdecks as a X-Plane plugin.
Cockpitdecks is written in the python language. So to be executed inside X-Plane as a plugin, Cockpitdecks needs the [XPPython3](https://xppython3.readthedocs.io/) X-Plane plugin installed. XPPython3 plugin allow for execution of python code inside X-Plane.

# Cockpitdecks with connection to X-Plane through UDP

## Installation
Cockpitdecks is a regular python application and will run with python 3.10 or newer.
It is recommended to create a virtual environment and run Cockpitdecks from that environement (conda, mamba, venv are all OK). A set of packages need to be installed in that environment before Cockpitdeck can run.

```sh
(cockpit) % pip list  
Package           Version
----------------- ---------
anyio             3.6.2
avwx-engine       1.8.10
certifi           2022.12.7
future            0.18.3
geographiclib     2.0
geopy             2.3.0
h11               0.14.0
httpcore          0.16.3
httpx             0.23.3
idna              3.4
iso8601           1.1.0
mergedeep         1.3.4
metar             1.9.0
mido              1.2.10
Pillow            9.4.0
pip               23.0
pyserial          3.5
python-dateutil   2.8.2
python-rtmidi     1.4.9
PyYAML            6.0
rfc3986           1.5.0
setuptools        67.2.0
six               1.16.0
sniffio           1.3.0
streamdeck        0.9.3
typing_extensions 4.4.0
wheel             0.38.4
xmltodict         0.13.0
```

### Cockpitdecks Helper Plugin
To execute long press commands, the Cockpitdecks Helper plugin needs to be installed in XPPython3 PythonPlugins folder.

```
... /X-Plane 12/resources/plugins/PythonPlugins/PI_decks_helper.py
```

## Usage
To start Cockpitdecks, use the start_cockpit.py script by supplying the X-Plane aircraft folder where deck confit resides. Start the python script `start_cockpit.py` and supply the folder name where `deckconfig` folder resides.

```sh
$ python start_cockpit.py "/Applications/X-Plane 12/Aircraft/Extra Aircraft/Toliss A321"
```

Cockpitdecks will look for `deckconfig` folder in that folder and start.

It will will repetitively try to connect to X-Plane. If it fails to connect, it infinitely tries again until it succeeds. If not connected, decks will load but no command will be issued to X-Plane and no data will come from X-Plane to update deck statuses.

# Cockpitdecks as a XPPython3 Plugin («SDK»)

## Installation

Cockpitdecks X-Plane Plugin must be installed in XPPython3 plugin folder:

```
... /X-Plane 12/resources/plugins/PythonPlugins/PI_decks.py
... /X-Plane 12/resources/plugins/PythonPlugins/decks/
```

It is then necessary to use XPPython3 Plugin to (pip) install a few python packages:

```
Pillow PyYAML mergedeep mido streamdeck pyserial metar avwx-engine (...more packages to come...)
```

XPPython3 scripts should be reloaded and plugin will start.

The plugin starts by looking at the existence of a `deckconfig` folder in the folder of the aircraft currently being used, if any. If such a folder is found, Cockpitdeck will load decks and start.
If the user changes aircraft, Cockpitdecks will change decks accordingly.
If no `deckconfig` folder is found, Cockpitdecks will display a logo image on each deck that is capable of displaying images. The first key available is used to toggle the X-Plane Map display. (This is the *default* deck.)

In this case, the Cockpitdecks Plugin Helper is not necessary.

# Troubleshooting

To report an issue with Cockpitdecks, you should always include the `XPPython3.log` file created in the X-Plane folder.

The level of information produced in the file is controlled by the logging level paramter. (Info=some information and warnings, Debug=a lot of information for debugging purpose, your XPPython3.log file may grow quite large.)