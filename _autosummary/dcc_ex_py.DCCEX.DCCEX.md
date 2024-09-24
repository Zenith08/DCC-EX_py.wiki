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

#### add_command_listener(callback)

Register a callback function to be called if we receive input from the DCC-EX Controller.

* **Parameters:**
  **callback** (`Callable`[[`DecodedCommand`], `None`]) – The function to be called, it is passed a DecodedCommand which contains all the relavent information. It is not required to return anything.
* **Return type:**
  `None`

#### remove_command_listener(callback)

Remove a callback function from the list of callbacks called when a packet is received.

* **Parameters:**
  **callback** (`Callable`[[`DecodedCommand`], `None`]) – The callback function to remove.
* **Return type:**
  `None`

#### send_command(command)

Send a string command to the DCC-EX Controller. Note that the command is not validated, a newline is added to the end of it though.
For pre-formatted commands, consider using one of the available helper classes instead.

* **Parameters:**
  **command** (`str`) – The string command to be sent to DCC-EX
* **Return type:**
  `None`
