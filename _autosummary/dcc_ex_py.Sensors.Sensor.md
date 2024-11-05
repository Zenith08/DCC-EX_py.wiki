# dcc_ex_py.Sensors.Sensor

### *class* dcc_ex_py.Sensors.Sensor(id, pin, inverted)

Bases: `object`

Represents a single sensor that can be monitored.

#### \_\_init_\_(id, pin, inverted)

## Internal Function, creating a new sensor has no meaning outside of the API.
Instantiates a Sensor when we first learn about it either because we created it or the command station told us about it.
If we don’t know this information at creation time, temporary values will be used and they will be filled in later.

* **Parameters:**
  * **id** (`int`) – The internal id of this sensor.
  * **pin** (`int`) – The digital pin on the arduino used by this sensor.
  * **inverted** (`bool`) – Whether the sensor has been digitally inverted by the command station or not.

### Methods

| [`__init__`](#dcc_ex_py.Sensors.Sensor.__init__)(id, pin, inverted)   | ## Internal Function, creating a new sensor has no meaning outside of the API.   |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------|

### Attributes

| [`id`](#dcc_ex_py.Sensors.Sensor.id)                     | The id of this sensor.                                                 |
|----------------------------------------------------------|------------------------------------------------------------------------|
| [`pin`](#dcc_ex_py.Sensors.Sensor.pin)                   | The digital pin on the arduino used by this sensor.                    |
| [`inverted`](#dcc_ex_py.Sensors.Sensor.inverted)         | Whether or not the command station is inverting this sensor.           |
| [`active`](#dcc_ex_py.Sensors.Sensor.active)             | Whether or not this sensor is detecting a train.                       |
| [`state_change`](#dcc_ex_py.Sensors.Sensor.state_change) | A set of listeners that will be called when this sensor changes state. |

#### \_pin_and_inverted_later(pin, inverted)

An internal initialization function triggered when we don’t know all of the information about this pin on instantiation.

* **Parameters:**
  * **pin** (`int`) – The digital pin on the Arduino used by this sensor.
  * **inverted** (`bool`) – Whether the sensor has been digitally inverted by the command station or not.
* **Return type:**
  `None`

#### \_set_state(active)

An internal notification when we recieve notice the pin state has changed from the command station.

* **Parameters:**
  **active** (`bool`) – Whether the sensor is currently detecting a train or not.
* **Return type:**
  `None`

#### active *: `bool`*

Whether or not this sensor is detecting a train.

#### id *: `int`*

The id of this sensor.

#### inverted *: `bool`*

Whether or not the command station is inverting this sensor.

#### pin *: `int`*

The digital pin on the arduino used by this sensor.

#### state_change *: `list`[`Callable`[[[`Sensor`](#dcc_ex_py.Sensors.Sensor), `bool`], `None`]]*

A set of listeners that will be called when this sensor changes state.
The function receives this Sensor and a bool of whether the sensor is active.
