# dcc_ex_py.DCCEX.DCCEX

### *class* dcc_ex_py.DCCEX.DCCEX(ip, port)

Bases: `object`

Defines a connection to a DCC-EX server and provides interfaces for interacting with the different capabilities supported by the hardware.

#### \_\_init_\_(ip, port)

Create a new connection to a DCC-EX Server

* **Parameters:**
  * **ip** (*str*) – The (local) ip address of the server to connect to. If you haven’t set this, it is probably ‘192.168.4.1’
  * **port** (*int*) – The numeric port to connect on, usually 2560.

### Methods

| [`__init__`](#dcc_ex_py.DCCEX.DCCEX.__init__)(ip, port)                               | Create a new connection to a DCC-EX Server   |
|---------------------------------------------------------------------------------------|----------------------------------------------|
| [`add_command_listener`](#dcc_ex_py.DCCEX.DCCEX.add_command_listener)(callback)       |                                              |
| [`remove_command_listener`](#dcc_ex_py.DCCEX.DCCEX.remove_command_listener)(callback) |                                              |
| [`send_command`](#dcc_ex_py.DCCEX.DCCEX.send_command)(command)                        |                                              |

#### \_init_listener()

* **Return type:**
  `None`

#### \_init_sockets(ip, port)

* **Return type:**
  `None`

#### \_listener()

Internal function where a listener thread waits to recieve messages from the server.

* **Return type:**
  `None`

#### add_command_listener(callback)

* **Return type:**
  `None`

#### remove_command_listener(callback)

* **Return type:**
  `None`

#### send_command(command)

* **Return type:**
  `None`
