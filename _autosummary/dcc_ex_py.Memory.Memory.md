# dcc_ex_py.Memory.Memory

### *class* dcc_ex_py.Memory.Memory(controller)

Bases: `object`

Wraps control of DCC-EX Memory and feedback on saved information.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance
:type controller: `Any`
:param controller: The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.Memory.Memory.__init__)(controller)   | Instantiated by the DCCEX Instance :type controller: `Any` :param controller: The DCCEX object that this instance controls.   |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| [`delete_eeprom`](#dcc_ex_py.Memory.Memory.delete_eeprom)()   | Requests the command station deletes the EEPROM memory.                                                                       |
| [`save_eeprom`](#dcc_ex_py.Memory.Memory.save_eeprom)()       | Requests the command station saves the created turnouts, sensors, and outputs to the EEPROM                                   |

### Attributes

| [`nTurnoutsSaved`](#dcc_ex_py.Memory.Memory.nTurnoutsSaved)   | The number of turnouts saved when the EEPROM was most recently saved.        |
|---------------------------------------------------------------|------------------------------------------------------------------------------|
| [`nSensorsSaved`](#dcc_ex_py.Memory.Memory.nSensorsSaved)     | The number of sensors saved when the EEPROM was most recently saved.         |
| [`nOutputsSaved`](#dcc_ex_py.Memory.Memory.nOutputsSaved)     | The number of digital outputs saved when the EEPROM was most recently saved. |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### delete_eeprom()

Requests the command station deletes the EEPROM memory.

* **Return type:**
  `None`

#### nOutputsSaved *: int*

The number of digital outputs saved when the EEPROM was most recently saved. 0 if memory has not been saved.

#### nSensorsSaved *: int*

The number of sensors saved when the EEPROM was most recently saved. 0 if memory has not been saved.

#### nTurnoutsSaved *: int*

The number of turnouts saved when the EEPROM was most recently saved. 0 if memory has not been saved.

#### save_eeprom()

Requests the command station saves the created turnouts, sensors, and outputs to the EEPROM

* **Return type:**
  `None`
