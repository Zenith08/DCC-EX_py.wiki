# dcc_ex_py.CVProgrammer.CVProgrammer

### *class* dcc_ex_py.CVProgrammer.CVProgrammer(controller)

Bases: `object`

Wraps the CV programming functionality of the DCC-EX system.
All callbacks come from the DCC-EX listener thread, while you are using it for work no messages will be processed from the command station.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance.

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.CVProgrammer.CVProgrammer.__init__)(controller)                            | Instantiated by the DCCEX Instance.                                                                           |
|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [`read_cv`](#dcc_ex_py.CVProgrammer.CVProgrammer.read_cv)(cv, callback)                            | Reads a target cv on the programming track.                                                                   |
| [`read_dcc_address`](#dcc_ex_py.CVProgrammer.CVProgrammer.read_dcc_address)(callback)              | Read the DCC address in use by the locomotive.                                                                |
| [`verify_cv`](#dcc_ex_py.CVProgrammer.CVProgrammer.verify_cv)(cv, expected, callback)              | DCC-EX tests the specified cv value against the expected value and returns the true value of the CV.          |
| [`verify_cv_bit`](#dcc_ex_py.CVProgrammer.CVProgrammer.verify_cv_bit)(cv, bit, expected, callback) | DCC-EX tests the specified bit of a cv value against the expected value and returns the true value of the CV. |
| [`write_cv`](#dcc_ex_py.CVProgrammer.CVProgrammer.write_cv)(cv, value, callback)                   | Writes the value to the target CV on the programming track.                                                   |
| [`write_cv_bit`](#dcc_ex_py.CVProgrammer.CVProgrammer.write_cv_bit)(cv, bit, state)                | Writes the target bit of the target CV on the programming track.                                              |
| [`write_cv_bit_main`](#dcc_ex_py.CVProgrammer.CVProgrammer.write_cv_bit_main)(cab, cv, bit, value) | Writes a single bit of the specified CV of the specified locomotive on the main track.                        |
| [`write_cv_main`](#dcc_ex_py.CVProgrammer.CVProgrammer.write_cv_main)(cab, cv, value)              | Writes a value to the specified CV of the target locomotive on the main track.                                |
| [`write_dcc_address`](#dcc_ex_py.CVProgrammer.CVProgrammer.write_dcc_address)(address, callback)   | Writes the target DCC address to the locomotive.                                                              |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### read_cv(cv, callback)

Reads a target cv on the programming track. (Only 1 loco can be on the programming track.)
Use read_dcc_address to read a locomotives address.

* **Parameters:**
  * **cv** (`int`) – The CV to read (1-1024).
  * **callback** (`Callable`[[`int`, `int`], `None`]) – A function to be called with the read CV value. Arguments are (cv, value), Value -1 indicates a failure.
* **Return type:**
  `None`

#### read_dcc_address(callback)

Read the DCC address in use by the locomotive. DCC-EX automatically reads the long or short address as needed.

* **Parameters:**
  **callback** (`Callable`[[`int`], `None`]) – A function to be called with the read DCC address. Arguments are (address), -1 is a failure.
* **Return type:**
  `None`

#### verify_cv(cv, expected, callback)

DCC-EX tests the specified cv value against the expected value and returns the true value of the CV.
Runs faster if the CV matches the expected value.

* **Parameters:**
  * **cv** (`int`) – The CV to check against (1-1024).
  * **expected** (`int`) – The expected value of the CV in question (0-255).
  * **callback** (`Callable`[[`int`, `int`], `None`]) – A function to be called with the read CV value. Arguments are (cv, value), -1 is a failure.
* **Return type:**
  `None`

#### verify_cv_bit(cv, bit, expected, callback)

DCC-EX tests the specified bit of a cv value against the expected value and returns the true value of the CV.
Runs faster if the CV matches the expected value.

* **Parameters:**
  * **cv** (`int`) – The CV to check against (1-1024).
  * **bit** (`int`) – The individual bit to check (0-7, 0 is least significant).
  * **expected** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether we expect the bit to be 1 (ON) or 0 (OFF).
  * **callback** (`Callable`[[`int`, `int`, `int`], `None`]) – A function to be called with the read CV value. Arguments are (cv, bit, value), -1 is a failure.
* **Return type:**
  `None`

#### write_cv(cv, value, callback)

Writes the value to the target CV on the programming track.

* **Parameters:**
  * **cv** (`int`) – The CV to write to (1-1024).
  * **value** (`int`) – The value to write to the CV (0-255).
  * **callback** (`Callable`[[`int`, `int`], `None`]) – A function to be called with the written CV value. Arguments are (cv, value), -1 is a failure.
* **Return type:**
  `None`

#### write_cv_bit(cv, bit, state)

Writes the target bit of the target CV on the programming track.
The response for this callback is undocumented and as such no callbacks are provided.

* **Parameters:**
  * **cv** (`int`) – The CV to write to (1-1024).
  * **bit** (`int`) – The individual bit to write (0-7).
  * **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to set the target bit ON (1) or OFF (0)
* **Return type:**
  `None`

#### write_cv_bit_main(cab, cv, bit, value)

Writes a single bit of the specified CV of the specified locomotive on the main track.

* **Parameters:**
  * **cab** (`int`) – The DCC address of the train to target.
  * **cv** (`int`) – The configuration value on the locomotive to write (0-1024).
  * **bit** (`int`) – The individual bit to write (0-7).
  * **value** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether the target bit should be ON (1) or OFF (0)
* **Return type:**
  `None`

#### write_cv_main(cab, cv, value)

Writes a value to the specified CV of the target locomotive on the main track.

* **Parameters:**
  * **cab** (`int`) – The DCC address of the train to target.
  * **cv** (`int`) – The configuration value on the locomotive to write (1-1024).
  * **value** (`int`) – The value to write to the CV (0-255).
* **Return type:**
  `None`

#### write_dcc_address(address, callback)

Writes the target DCC address to the locomotive. DCC-EX automatically selects between long and short addresses as needed.

* **Parameters:**
  * **address** (`int`) – The DCC address to write to the target locomotive.
  * **callback** (`Callable`[[`int`], `None`]) – A function to be called with the read CV value. Arguments are (address), -1 is a failure.
* **Return type:**
  `None`
