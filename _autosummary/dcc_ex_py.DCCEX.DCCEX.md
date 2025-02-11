# dcc_ex_py.DCCEX.DCCEX

### *class* dcc_ex_py.DCCEX.DCCEX(ip, port, testMode=False)

Bases: `object`

Defines a connection to a DCC-EX server and provides interfaces for interacting with the different capabilities supported by the hardware.

#### \_\_init_\_(ip, port, testMode=False)

Create a new connection to a DCC-EX Server

* **Parameters:**
  * **ip** (`str`) – The (local) ip address of the server to connect to. If you haven’t set this, it is probably ‘192.168.4.1’
  * **port** (`int`) – The numeric port to connect on, usually 2560.
  * **testMode** (`bool`) – Used by the PyTest system to disable networking. Should be set to False for normal operation.

### Methods

| [`__init__`](#dcc_ex_py.DCCEX.DCCEX.__init__)(ip, port[, testMode])                   | Create a new connection to a DCC-EX Server                                                            |
|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [`add_command_listener`](#dcc_ex_py.DCCEX.DCCEX.add_command_listener)(callback)       | Register a callback function to be called if we receive input from the DCC-EX Controller.             |
| [`quit`](#dcc_ex_py.DCCEX.DCCEX.quit)()                                               | Gracefully shut down the connection to DCC-EX by stopping the listener thread and closing the socket. |
| [`remove_command_listener`](#dcc_ex_py.DCCEX.DCCEX.remove_command_listener)(callback) | Remove a callback function from the list of callbacks called when a packet is received.               |
| [`send_command`](#dcc_ex_py.DCCEX.DCCEX.send_command)(command)                        | Send a string command to the DCC-EX Controller.                                                       |

### Attributes

| [`ip`](#dcc_ex_py.DCCEX.DCCEX.ip)                         | The ip address of the DCC-EX server this instance is connected to.   |
|-----------------------------------------------------------|----------------------------------------------------------------------|
| [`port`](#dcc_ex_py.DCCEX.DCCEX.port)                     | The port of the DCC-EX server this instance is connected to.         |
| [`track_power`](#dcc_ex_py.DCCEX.DCCEX.track_power)       | Wrapper for track power commands.                                    |
| [`train_engines`](#dcc_ex_py.DCCEX.DCCEX.train_engines)   | Wrapper for train engine commands.                                   |
| [`accessories`](#dcc_ex_py.DCCEX.DCCEX.accessories)       | Wrapper for accessory decoder commands.                              |
| [`turnouts`](#dcc_ex_py.DCCEX.DCCEX.turnouts)             | Wrapper for turnout commands.                                        |
| [`sensors`](#dcc_ex_py.DCCEX.DCCEX.sensors)               | Wrapper for sensor commands.                                         |
| [`digitalOutputs`](#dcc_ex_py.DCCEX.DCCEX.digitalOutputs) | Wrapper for digital output commands.                                 |
| [`memory`](#dcc_ex_py.DCCEX.DCCEX.memory)                 | Wrapper for memory commands.                                         |
| [`programming`](#dcc_ex_py.DCCEX.DCCEX.programming)       | Wrapper for CV programming commands.                                 |

#### \_init_listener()

Internal function to start the listener thread.

* **Return type:**
  `None`

#### \_init_sockets()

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

#### digitalOutputs *: [`DigitalOutputs`](dcc_ex_py.DigitalOutputs.DigitalOutputs.md#dcc_ex_py.DigitalOutputs.DigitalOutputs)*

Wrapper for digital output commands.

#### ip *: `str`*

The ip address of the DCC-EX server this instance is connected to.

#### memory *: [`Memory`](dcc_ex_py.Memory.Memory.md#dcc_ex_py.Memory.Memory)*

Wrapper for memory commands.

#### port *: `int`*

The port of the DCC-EX server this instance is connected to.

#### programming *: [`CVProgrammer`](dcc_ex_py.CVProgrammer.CVProgrammer.md#dcc_ex_py.CVProgrammer.CVProgrammer)*

Wrapper for CV programming commands.

#### quit()

Gracefully shut down the connection to DCC-EX by stopping the listener thread and closing the socket.

* **Return type:**
  `None`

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
