# dcc_ex_py.Sensors.Sensors

### *class* dcc_ex_py.Sensors.Sensors(controller)

Bases: `object`

Wraps control of DCC-EX Sensors and handles inputs received from them.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.Sensors.Sensors.__init__)(controller)                  | Instantiated by the DCCEX Instance                                                               |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [`define_sensor`](#dcc_ex_py.Sensors.Sensors.define_sensor)(id, pin, inverted) | Defines a new sensor with the command station based on the given information.                    |
| [`delete_sensor`](#dcc_ex_py.Sensors.Sensors.delete_sensor)(id)                | Requests a sensor be deleted from the command station.                                           |
| [`get_sensor`](#dcc_ex_py.Sensors.Sensors.get_sensor)(id)                      | Returns the local representation of the target sensor, or an invalid sensor if it doesn't exist. |
| [`has_sensor`](#dcc_ex_py.Sensors.Sensors.has_sensor)(id)                      | Checks if we have local knowledge of the given sensor.                                           |
| [`refresh_sensors`](#dcc_ex_py.Sensors.Sensors.refresh_sensors)()              | Asks the command station to inform us of all currently connected sensors and their states.       |

### Attributes

| [`sensors`](#dcc_ex_py.Sensors.Sensors.sensors)               | The local representation of each known sensor.              |
|---------------------------------------------------------------|-------------------------------------------------------------|
| [`sensor_changed`](#dcc_ex_py.Sensors.Sensors.sensor_changed) | A list of callbacks called whenever a sensor state changes. |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### \_trigger_callbacks(sensor, id, active)

#### define_sensor(id, pin, inverted)

Defines a new sensor with the command station based on the given information.
Returns the sensor created. However, does not check the return value from the server, it may not be initialized by the time it is recieved.
This can be checked with has_sensor.

* **Parameters:**
  * **id** (`int`) – The internal id of the sensor.
  * **pin** (`int`) – The digital pin on the Arduino used by this sensor.
  * **inverted** (`bool`) – Whether the sensor is digitally inverted or not.
* **Return type:**
  [`Sensor`](dcc_ex_py.Sensors.Sensor.md#dcc_ex_py.Sensors.Sensor)

#### delete_sensor(id)

Requests a sensor be deleted from the command station.

* **Parameters:**
  **id** (`int`) – The id of the sensor to delete.
* **Return type:**
  `None`

#### get_sensor(id)

Returns the local representation of the target sensor, or an invalid sensor if it doesn’t exist.

* **Parameters:**
  **id** (`int`) – The id of the sensor to get.
* **Return type:**
  [`Sensor`](dcc_ex_py.Sensors.Sensor.md#dcc_ex_py.Sensors.Sensor)
* **Returns:**
  The local sensor if present, a new Sensor with id -1 otherwise.

#### has_sensor(id)

Checks if we have local knowledge of the given sensor.

* **Parameters:**
  **id** (`int`) – The id of the sensor to check for.
* **Return type:**
  `bool`
* **Returns:**
  True if the sensor is known about locally, false otherwise.

#### refresh_sensors()

Asks the command station to inform us of all currently connected sensors and their states.

* **Return type:**
  `None`

#### sensor_changed *: list[Callable[[Sensor, int, bool], None]]*

A list of callbacks called whenever a sensor state changes.

#### sensors *: dict[int, Sensor]*

The local representation of each known sensor.
