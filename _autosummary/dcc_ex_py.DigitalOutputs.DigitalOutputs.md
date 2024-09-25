# dcc_ex_py.DigitalOutputs.DigitalOutputs

### *class* dcc_ex_py.DigitalOutputs.DigitalOutputs(controller)

Bases: `object`

Wraps control of DCC-EX digital output pins for easy control and monitoring.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance.

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.DigitalOutputs.DigitalOutputs.__init__)(controller)                       | Instantiated by the DCCEX Instance.                                                         |
|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [`create_output_pin`](#dcc_ex_py.DigitalOutputs.DigitalOutputs.create_output_pin)(id, pin, flags) | Defines an output pin on the DCC-EX board if it hasn't already been with the given inputs.  |
| [`delete_output_pin`](#dcc_ex_py.DigitalOutputs.DigitalOutputs.delete_output_pin)(id)             | Deletes the output pin at the given id.                                                     |
| [`refresh_output_pins`](#dcc_ex_py.DigitalOutputs.DigitalOutputs.refresh_output_pins)()           | Asks the command station to tell us about each of it's digital output pins and their state. |
| [`set_output_pin`](#dcc_ex_py.DigitalOutputs.DigitalOutputs.set_output_pin)(id, state)            | Turns the output pin on or off.                                                             |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### create_output_pin(id, pin, flags)

Defines an output pin on the DCC-EX board if it hasn’t already been with the given inputs.

* **Parameters:**
  * **id** (`int`) – The id assigned tot he pin. These ids are shared with sensors.
  * **pin** (`int`) – The digital output pin on the Arduino this output uses.
  * **flags** ([`IFlag`](dcc_ex_py.Helpers.IFlag.md#dcc_ex_py.Helpers.IFlag)) – A set of flags to define the output pin behaviors.
* **Return type:**
  [`DigitalOutput`](dcc_ex_py.DigitalOutputs.DigitalOutput.md#dcc_ex_py.DigitalOutputs.DigitalOutput)
* **Returns:**
  A local representation of the digital output created.

#### delete_output_pin(id)

Deletes the output pin at the given id. (id is based on the DCC-EX board not the arduino pin.) Also deletes the local isntance of the pin.

* **Parameters:**
  **id** (`int`) – The id of the digital output to delete.
* **Return type:**
  `None`

#### refresh_output_pins()

Asks the command station to tell us about each of it’s digital output pins and their state.

* **Return type:**
  `None`

#### set_output_pin(id, state)

Turns the output pin on or off.

* **Parameters:**
  * **id** (`int`) – The id of the output pin to change.
  * **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to turn the pin on or off.
* **Return type:**
  `None`
