# dcc_ex_py.TrainEngines.TrainEngines

### *class* dcc_ex_py.TrainEngines.TrainEngines(controller)

Bases: `object`

Wraps control of DCC-EX Cab Control and handles feedback.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.TrainEngines.TrainEngines.__init__)(controller)                        | Instantiated by the DCCEX Instance                              |
|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [`emergency_stop`](#dcc_ex_py.TrainEngines.TrainEngines.emergency_stop)()                      | Emergency stops all trains, leaves track power on.              |
| [`forget_all_locos`](#dcc_ex_py.TrainEngines.TrainEngines.forget_all_locos)()                  | Deletes all locomotives from the command station.               |
| [`forget_loco`](#dcc_ex_py.TrainEngines.TrainEngines.forget_loco)(cab)                         | Asks the command station to forget about the target locomotive. |
| [`set_cab_function`](#dcc_ex_py.TrainEngines.TrainEngines.set_cab_function)(cab, function, on) | Sets a given function on a train to on or off.                  |
| [`set_speed`](#dcc_ex_py.TrainEngines.TrainEngines.set_speed)(cab, speed, direction)           | Sets the speed of a target train engine in a given direction.   |

### Attributes

| [`maxEngines`](#dcc_ex_py.TrainEngines.TrainEngines.maxEngines)   | The max number of engines the command station supports at the same time based on onboard memory (0 if not checked, doesn't include power limitations).   |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### emergency_stop()

Emergency stops all trains, leaves track power on.

* **Return type:**
  `None`

#### forget_all_locos()

Deletes all locomotives from the command station.

* **Return type:**
  `None`

#### forget_loco(cab)

Asks the command station to forget about the target locomotive. The command station will stop sending speed information for this train.

* **Parameters:**
  **cab** (`int`) – The DCC address of the train to forget about.
* **Return type:**
  `None`

#### maxEngines *: int*

The max number of engines the command station supports at the same time based on onboard memory (0 if not checked, doesn’t include power limitations).

#### set_cab_function(cab, function, on)

Sets a given function on a train to on or off.

* **Parameters:**
  * **cab** (`int`) – The DCC address of the target train.
  * **function** (`int`) – The function on the decoder to set (0-28).
  * **on** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to set the given function on or off.
* **Return type:**
  `None`

#### set_speed(cab, speed, direction)

Sets the speed of a target train engine in a given direction.

* **Parameters:**
  * **cab** (`int`) – The DCC address of the train to control.
  * **speed** (`int`) – The speed to set the train to (0-126), -1 is emergency stop.
  * **direction** ([`Direction`](dcc_ex_py.Helpers.Direction.md#dcc_ex_py.Helpers.Direction)) – Whether the train should go forwards or backwards.
* **Return type:**
  `None`
