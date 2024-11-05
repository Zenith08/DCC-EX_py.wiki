# dcc_ex_py.Turnouts.Turnouts

### *class* dcc_ex_py.Turnouts.Turnouts(controller)

Bases: `object`

Wraps control of DCC-EX Turnouts and handles feedback.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.Turnouts.Turnouts.__init__)(controller)                                                 | Instantiated by the DCCEX Instance                                                                       |
|-----------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| [`create_dcc_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_dcc_turnout)(id, linear_address)                     | Defines a turnout on the command station using a linear address DCC accessory decoder.                   |
| [`create_dcc_turnout_subaddress`](#dcc_ex_py.Turnouts.Turnouts.create_dcc_turnout_subaddress)(id, address, ...) | Defines a turnout on the command station using an address and subaddress DCC accessory decoder.          |
| [`create_gpio_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_gpio_turnout)(id, pin)                              | Defines a turnout on the command station controlled digitally by an output pin on the Arduino.           |
| [`create_servo_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_servo_turnout)(id, pin, ...)                       | Defines a turnout on the command station controlled by a servo attached to a digital pin on the Arduino. |
| [`delete_turnout`](#dcc_ex_py.Turnouts.Turnouts.delete_turnout)(id)                                             | Deletes a turnout on the command station.                                                                |
| [`refresh_turnouts`](#dcc_ex_py.Turnouts.Turnouts.refresh_turnouts)()                                           | Asks the command station to give us information on all defined turnouts.                                 |
| [`set_turnout`](#dcc_ex_py.Turnouts.Turnouts.set_turnout)(id, state)                                            | Sets the turnout at the given id to a target state.                                                      |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### create_dcc_turnout(id, linear_address)

Defines a turnout on the command station using a linear address DCC accessory decoder.

* **Parameters:**
  * **id** (`int`) – The id of the turnout to create.
  * **linear_address** (`int`) – The linear address of the accessory decoder + channel combination to set.
* **Return type:**
  [`Turnout`](dcc_ex_py.Turnouts.Turnout.md#dcc_ex_py.Turnouts.Turnout)

#### create_dcc_turnout_subaddress(id, address, subaddress)

Defines a turnout on the command station using an address and subaddress DCC accessory decoder.

* **Parameters:**
  * **id** (`int`) – The id of the turnout to create.
  * **address** (`int`) – The non-linear address of the accessory decoder + channel combination to set.
  * **subaddress** (`int`) – For accessory decoders with multiple functions, subaddress chooses the function within the decoder.
* **Return type:**
  [`Turnout`](dcc_ex_py.Turnouts.Turnout.md#dcc_ex_py.Turnouts.Turnout)

#### create_gpio_turnout(id, pin)

Defines a turnout on the command station controlled digitally by an output pin on the Arduino.

* **Parameters:**
  * **id** (`int`) – The id of the turnout to create.
  * **pin** (`int`) – The digital pin on the Arduino this turnout uses.
* **Return type:**
  [`Turnout`](dcc_ex_py.Turnouts.Turnout.md#dcc_ex_py.Turnouts.Turnout)

#### create_servo_turnout(id, pin, thrown_position, closed_position, profile)

Defines a turnout on the command station controlled by a servo attached to a digital pin on the Arduino.

* **Parameters:**
  * **id** (`int`) – The id of the turnout to create.
  * **pin** (`int`) – The digital pin on the Arduino this turnout uses.
  * **thrown_position** (`int`) – The PWM frequency to use when the turnout is thrown.
  * **closed_position** (`int`) – The PWM frequency to use when the turnout is closed.
  * **profile** ([`TurnoutProfiles`](dcc_ex_py.Helpers.TurnoutProfiles.md#dcc_ex_py.Helpers.TurnoutProfiles)) – Defines how quickly the turnout should be instructed to switch from one state to the other.
* **Return type:**
  [`Turnout`](dcc_ex_py.Turnouts.Turnout.md#dcc_ex_py.Turnouts.Turnout)

#### delete_turnout(id)

Deletes a turnout on the command station.

* **Parameters:**
  **id** (`int`) – The id of the turnout to delete.
* **Return type:**
  `None`

#### refresh_turnouts()

Asks the command station to give us information on all defined turnouts.

* **Return type:**
  `None`

#### set_turnout(id, state)

Sets the turnout at the given id to a target state.

* **Parameters:**
  * **id** (`int`) – The id of the turnout to set.
  * **state** ([`TurnoutState`](dcc_ex_py.Helpers.TurnoutState.md#dcc_ex_py.Helpers.TurnoutState)) – Whether to set the turnout to closed (normal) or thrown (open/branch).
* **Return type:**
  `None`
