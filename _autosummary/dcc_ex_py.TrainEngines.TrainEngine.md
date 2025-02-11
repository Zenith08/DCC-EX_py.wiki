# dcc_ex_py.TrainEngines.TrainEngine

### *class* dcc_ex_py.TrainEngines.TrainEngine(trainEngines, cab)

Bases: `object`

Represents an engine currently active on the track that the command station knows about.

#### \_\_init_\_(trainEngines, cab)

## Internal Function, creating a new Train Engine has no meaning if called outside of the API.
Instantiates a Train Engine when we first learn about it because the command station told us about it.

Train Engines are not created when we first define them and are only created by broadcasts from the command staiton.

* **Parameters:**
  * **trainEngines** (`Any`) – The local TrainEngines that owns this train. Used for sending commands out from this object.
  * **cab** (`int`) – The DCC address of this locomotive (Locomotive and Accessory addresses are independent).

### Methods

| [`__init__`](#dcc_ex_py.TrainEngines.TrainEngine.__init__)(trainEngines, cab)        | ## Internal Function, creating a new Train Engine has no meaning if called outside of the API.   |
|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [`get_function`](#dcc_ex_py.TrainEngines.TrainEngine.get_function)(function)         | Checks if a given function is active or not on the locomotive.                                   |
| [`set_function`](#dcc_ex_py.TrainEngines.TrainEngine.set_function)(function, active) | Sets the target function on or off for this train.                                               |
| [`set_speed`](#dcc_ex_py.TrainEngines.TrainEngine.set_speed)(speed, direction)       | Sets the train engine's speed and direction.                                                     |

### Attributes

| [`trainEngines`](#dcc_ex_py.TrainEngines.TrainEngine.trainEngines)   | An internal reference to our own controls so they can be controlled from this local instance.   |
|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [`cab`](#dcc_ex_py.TrainEngines.TrainEngine.cab)                     | The id of the train engine being controlled.                                                    |
| [`speed`](#dcc_ex_py.TrainEngines.TrainEngine.speed)                 | The speed of the engine without direction (0 - 126).                                            |
| [`direction`](#dcc_ex_py.TrainEngines.TrainEngine.direction)         | The direction of the engine.                                                                    |
| [`functions`](#dcc_ex_py.TrainEngines.TrainEngine.functions)         | An int where each bit represents a given function and whether it is on or off.                  |

#### \_information_received(speedDir, func)

An internal notificaiton to update the train engine information based on information received from the broadcast.

* **Parameters:**
  * **speed** – The speed of the engine where bits 0-6 are speed from 1-128 and bit 7 is direction.
  * **func** (`int`) – The bit pattern for activated functions.
* **Return type:**
  `None`

#### cab *: `int`*

The id of the train engine being controlled.

#### direction *: [`Direction`](dcc_ex_py.Helpers.Direction.md#dcc_ex_py.Helpers.Direction)*

The direction of the engine.

#### functions *: `int`*

An int where each bit represents a given function and whether it is on or off. Parse with get_function

#### get_function(function)

Checks if a given function is active or not on the locomotive.

* **Parameters:**
  **function** (`int`) – The function on the train to check (0-31).
* **Return type:**
  [`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)
* **Returns:**
  ActiveState.ON if the given function is active, otherwise ActiveState.OFF

#### set_function(function, active)

Sets the target function on or off for this train. Does not update the local value, they are only updated from broadcasts.

* **Parameters:**
  * **function** (`int`) – The function to adjust (0-31).
  * **active** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to turn the function on or off. You must manually turn off functions that should not be latched.
* **Return type:**
  `None`

#### set_speed(speed, direction)

Sets the train engine’s speed and direction. Does not update the local values, they are only updated from broadcasts.

* **Parameters:**
  * **speed** (`int`) – The new speed to set the train to (0-126), -1 is emergency stop.
  * **direction** ([`Direction`](dcc_ex_py.Helpers.Direction.md#dcc_ex_py.Helpers.Direction)) – The direction to move the train in.
* **Return type:**
  `None`

#### speed *: `int`*

The speed of the engine without direction (0 - 126).

#### trainEngines *: [`TrainEngines`](dcc_ex_py.TrainEngines.TrainEngines.md#dcc_ex_py.TrainEngines.TrainEngines)*

An internal reference to our own controls so they can be controlled from this local instance.
