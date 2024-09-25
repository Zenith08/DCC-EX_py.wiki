# dcc_ex_py.TrackPower.TrackPower

### *class* dcc_ex_py.TrackPower.TrackPower(controller)

Bases: `object`

Wraps control of DCC-EX Track Power and provides access to power usage diagnostics.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.TrackPower.TrackPower.__init__)(controller)                         | Instantiated by the DCCEX Instance                                                   |
|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`power_all_tracks`](#dcc_ex_py.TrackPower.TrackPower.power_all_tracks)(power)              | Asks the command station to change the power of all tracks to the given power state. |
| [`power_select_track`](#dcc_ex_py.TrackPower.TrackPower.power_select_track)(power, track)   | Asks the command station to set the target tracks power to the given state.          |
| [`refresh_power_information`](#dcc_ex_py.TrackPower.TrackPower.refresh_power_information)() | Asks the command station to tell us what power is being used on each track.          |

### Attributes

| [`mainOn`](#dcc_ex_py.TrackPower.TrackPower.mainOn)           | The status of power to the Main track.                                               |
|---------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`progOn`](#dcc_ex_py.TrackPower.TrackPower.progOn)           | The status of power to the programming track.                                        |
| [`currentMain`](#dcc_ex_py.TrackPower.TrackPower.currentMain) | The most recent report of power draw from the main track (0 if not checked).         |
| [`currentMax`](#dcc_ex_py.TrackPower.TrackPower.currentMax)   | The most recent report of the max power draw from the main track (0 if not checked). |
| [`currentTrip`](#dcc_ex_py.TrackPower.TrackPower.currentTrip) | The most recent report of circuit trip power draw (0 if not checked).                |

#### \_command_received(command)

Internal listener to catch changes on the command station both caused by this program and other connections.

* **Parameters:**
  **command** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The command we received after parsing it into a helper class.
* **Return type:**
  `None`

#### currentMain *: float*

The most recent report of power draw from the main track (0 if not checked).

#### currentMax *: float*

The most recent report of the max power draw from the main track (0 if not checked).

#### currentTrip *: float*

The most recent report of circuit trip power draw (0 if not checked).

#### mainOn *: bool*

The status of power to the Main track.

#### power_all_tracks(power)

Asks the command station to change the power of all tracks to the given power state.

* **Parameters:**
  **power** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to turn the main and programming tracks on or off.
* **Return type:**
  `None`

#### power_select_track(power, track)

Asks the command station to set the target tracks power to the given state.

* **Parameters:**
  * **power** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to turn the track on or off.
  * **track** ([`Track`](dcc_ex_py.Helpers.Track.md#dcc_ex_py.Helpers.Track)) – The track to set the power on, either: Main, Programming, or Both.
* **Return type:**
  `None`

#### progOn *: bool*

The status of power to the programming track.

#### refresh_power_information()

Asks the command station to tell us what power is being used on each track.

* **Return type:**
  `None`
