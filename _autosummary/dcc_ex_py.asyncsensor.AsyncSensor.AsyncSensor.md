# dcc_ex_py.asyncsensor.AsyncSensor.AsyncSensor

### *class* dcc_ex_py.asyncsensor.AsyncSensor.AsyncSensor(parent)

Bases: `object`

Wraps a sensor into a reusable container that allows the use of asyncio to await for sensor conditions to be met.

#### \_\_init_\_(parent)

Wraps the target sensor (which must be created by the API) in an async sensor.

* **Parameters:**
  **parent** ([`Sensor`](dcc_ex_py.Sensors.Sensor.md#dcc_ex_py.Sensors.Sensor)) – The representation of the physical sensor to interact asynchronously with.

### Methods

| [`__init__`](#dcc_ex_py.asyncsensor.AsyncSensor.AsyncSensor.__init__)(parent)   | Wraps the target sensor (which must be created by the API) in an async sensor.                                                                        |
|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`active`](#dcc_ex_py.asyncsensor.AsyncSensor.AsyncSensor.active)()             | The primary asynchronous function, expected to be used as await asyncsensor.active(), pauses an asyncio event loop until this sensor detects a train. |

#### \_asyncQueue *: `Queue`[`Any`]*

An asyncio object that handles the more involved implementations of asynchronous functions.

#### \_listener(sensor, active)

Internal listener provided by the sensor when it has been activated (state changed),
forwards that feedback onto any waiting event loops if the sensor was activated (detecting a train).

* **Parameters:**
  * **sensor** ([`Sensor`](dcc_ex_py.Sensors.Sensor.md#dcc_ex_py.Sensors.Sensor)) – The parent sensor that invoked the callback (unused).
  * **active** (`bool`) – Whether the sensor is detecting a train (True) or not (False).
* **Return type:**
  `None`

#### \_loops *: `Queue`[`AbstractEventLoop`]*

A local list of functions awaiting callbacks. Allows transfering callbacks from the DCC-EX listener thread onto the event loops thread.

#### \_parent *: [`Sensor`](dcc_ex_py.Sensors.Sensor.md#dcc_ex_py.Sensors.Sensor)*

The internal store for our own sensor. It is the only way to retrieve information about the underlying sensor of this object.

#### *async* active()

The primary asynchronous function, expected to be used as await asyncsensor.active(),
pauses an asyncio event loop until this sensor detects a train.

* **Return type:**
  `Any`
* **Returns:**
  True, a discard value required by the Async Queue but not meaningful. (Type hint is Any to indicate this value is meaningless).
