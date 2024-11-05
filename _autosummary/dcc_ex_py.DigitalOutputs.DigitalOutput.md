# dcc_ex_py.DigitalOutputs.DigitalOutput

### *class* dcc_ex_py.DigitalOutputs.DigitalOutput(digitalOutputs, id, pin, iflag)

Bases: `object`

Represents a single digital output that can be monitored.

#### \_\_init_\_(digitalOutputs, id, pin, iflag)

## Internal Function, creating a new output has no meaning if called outside of the API.
Instantiates a digital output when we first learn about it either because we created it or the command station told us about it.
If we don’t know this information at creation time, temporary values will be used and they will be filled in later.

* **Parameters:**
  * **digitalOutputs** (`Any`) – The local DigitalOutputs that owns this output, used for sending commands from this object.
  * **id** (`int`) – The internal id of this output.
  * **pin** (`int`) – The digital output pin on the arduino used by this output.
  * **iflag** ([`IFlag`](dcc_ex_py.Helpers.IFlag.md#dcc_ex_py.Helpers.IFlag)) – The flags defining the behavior of this output.

### Methods

| [`__init__`](#dcc_ex_py.DigitalOutputs.DigitalOutput.__init__)(digitalOutputs, id, pin, iflag)   | ## Internal Function, creating a new output has no meaning if called outside of the API.   |
|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| [`set_state`](#dcc_ex_py.DigitalOutputs.DigitalOutput.set_state)(state)                          | Turn the output pin on or off.                                                             |

### Attributes

| [`digitalOutputs`](#dcc_ex_py.DigitalOutputs.DigitalOutput.digitalOutputs)   | An internal reference to our own outputs so they can be controlled from this local instance.   |
|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [`id`](#dcc_ex_py.DigitalOutputs.DigitalOutput.id)                           | The internal id of this output.                                                                |
| [`pin`](#dcc_ex_py.DigitalOutputs.DigitalOutput.pin)                         | The pin on the arduino used by this output.                                                    |
| [`iflag`](#dcc_ex_py.DigitalOutputs.DigitalOutput.iflag)                     | The iflag defining special behavior of this output.                                            |
| [`state`](#dcc_ex_py.DigitalOutputs.DigitalOutput.state)                     | Whether this output is active or not.                                                          |

#### \_pin_and_flag_later(pin, iflag)

An internal initialization function triggered when we don’t know all of the information about this pin on instantiation.

* **Parameters:**
  * **pin** (`int`) – The digital output pin on the Arduino used by this output.
  * **iflag** ([`IFlag`](dcc_ex_py.Helpers.IFlag.md#dcc_ex_py.Helpers.IFlag)) – The flags defining the behavior of this output.
* **Return type:**
  `None`

#### \_set_state(state)

An internal notification when we recieve notice the pin state has changed from the command station.

* **Parameters:**
  **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – The updated state of this digital pin.
* **Return type:**
  `None`

#### digitalOutputs *: [`DigitalOutputs`](dcc_ex_py.DigitalOutputs.DigitalOutputs.md#dcc_ex_py.DigitalOutputs.DigitalOutputs)*

An internal reference to our own outputs so they can be controlled from this local instance.

#### id *: `int`*

The internal id of this output.

#### iflag *: [`IFlag`](dcc_ex_py.Helpers.IFlag.md#dcc_ex_py.Helpers.IFlag)*

The iflag defining special behavior of this output.

#### pin *: `int`*

The pin on the arduino used by this output.

#### set_state(state)

Turn the output pin on or off.

* **Parameters:**
  **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – The desired state of this digital pin.
* **Return type:**
  `None`

#### state *: [`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)*

Whether this output is active or not.
