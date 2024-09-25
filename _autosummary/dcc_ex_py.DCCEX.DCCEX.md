# dcc_ex_py.DCCEX.DCCEX

### *class* dcc_ex_py.DCCEX.DCCEX(ip, port)

Bases: `object`

Defines a connection to a DCC-EX server and provides interfaces for interacting with the different capabilities supported by the hardware.

#### \_\_init_\_(ip, port)

Create a new connection to a DCC-EX Server

* **Parameters:**
  * **ip** (`str`) – The (local) ip address of the server to connect to. If you haven’t set this, it is probably ‘192.168.4.1’
  * **port** (`int`) – The numeric port to connect on, usually 2560.

### Methods

| [`__init__`](#dcc_ex_py.DCCEX.DCCEX.__init__)(ip, port)                               | Create a new connection to a DCC-EX Server                                                |
|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [`add_command_listener`](#dcc_ex_py.DCCEX.DCCEX.add_command_listener)(callback)       | Register a callback function to be called if we receive input from the DCC-EX Controller. |
| [`remove_command_listener`](#dcc_ex_py.DCCEX.DCCEX.remove_command_listener)(callback) | Remove a callback function from the list of callbacks called when a packet is received.   |
| [`send_command`](#dcc_ex_py.DCCEX.DCCEX.send_command)(command)                        | Send a string command to the DCC-EX Controller.                                           |

### Attributes

| [`track_power`](#dcc_ex_py.DCCEX.DCCEX.track_power)     | Wrapper for track power commands.       |
|---------------------------------------------------------|-----------------------------------------|
| [`train_engines`](#dcc_ex_py.DCCEX.DCCEX.train_engines) | Wrapper for train engine commands.      |
| [`accessories`](#dcc_ex_py.DCCEX.DCCEX.accessories)     | Wrapper for accessory decoder commands. |
| [`turnouts`](#dcc_ex_py.DCCEX.DCCEX.turnouts)           | Wrapper for turnout commands.           |
| [`sensors`](#dcc_ex_py.DCCEX.DCCEX.sensors)             | Wrapper for sensor commands.            |
| [`gpio`](#dcc_ex_py.DCCEX.DCCEX.gpio)                   | Wrapper for digital output commands.    |
| [`memory`](#dcc_ex_py.DCCEX.DCCEX.memory)               | Wrapper for memory commands.            |

#### \_init_listener()

Internal function to start the listener thread.

* **Return type:**
  `None`

#### \_init_sockets(ip, port)

Internal function to create socket objects and connect to the server.

* **Return type:**
  `None`

#### \_listener()

Internal function where a listener thread waits to recieve messages from the server.

* **Return type:**
  `None`

#### accessories *: [`Accessories`](dcc_ex_py.AccessoryDecoders.Accessories.md#dcc_ex_py.AccessoryDecoders.Accessories)*

Wrapper for accessory decoder commands.

#### add_command_listener(callback)

Register a callback function to be called if we receive input from the DCC-EX Controller.

* **Parameters:**
  **callback** (`Callable`[[[`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)], `None`]) – The function to be called, it is passed a DecodedCommand which contains all the relavent information. It is not required to return anything.
* **Return type:**
  `None`

#### gpio *: [`DigitalOutputs`](dcc_ex_py.DigitalOutputs.DigitalOutputs.md#dcc_ex_py.DigitalOutputs.DigitalOutputs)*

Wrapper for digital output commands.

#### memory *: [`Memory`](dcc_ex_py.Memory.Memory.md#dcc_ex_py.Memory.Memory)*

Wrapper for memory commands.

#### remove_command_listener(callback)

Remove a callback function from the list of callbacks called when a packet is received.

* **Parameters:**
  **callback** (`Callable`[[[`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)], `None`]) – The callback function to remove.
* **Return type:**
  `None`

#### send_command(command)

Send a string command to the DCC-EX Controller. Note that the command is not validated, a newline is added to the end of it though.
For pre-formatted commands, consider using one of the available helper classes instead.

* **Parameters:**
  **command** (`str`) – The string command to be sent to DCC-EX
* **Return type:**
  `None`

#### sensors *: [`Sensors`](dcc_ex_py.Sensors.Sensors.md#dcc_ex_py.Sensors.Sensors)*

Wrapper for sensor commands.

#### track_power *: [`TrackPower`](dcc_ex_py.TrackPower.TrackPower.md#dcc_ex_py.TrackPower.TrackPower)*

Wrapper for track power commands.

#### train_engines *: [`TrainEngines`](dcc_ex_py.TrainEngines.TrainEngines.md#dcc_ex_py.TrainEngines.TrainEngines)*

Wrapper for train engine commands.

#### turnouts *: [`Turnouts`](dcc_ex_py.Turnouts.Turnouts.md#dcc_ex_py.Turnouts.Turnouts)*

Wrapper for turnout commands.
