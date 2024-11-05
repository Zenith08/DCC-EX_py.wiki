# dcc_ex_py.Turnouts.Turnout

### *class* dcc_ex_py.Turnouts.Turnout(turnouts, id)

Bases: `object`

Represents a locally cached turnout and its properties.

#### \_\_init_\_(turnouts, id)

Instantiates a turnout at the point we do not have any information on it. Sets everything to temp values to fill in later.

* **Parameters:**
  **id** (`int`) – The id of the turnout to use.

### Methods

| [`__init__`](#dcc_ex_py.Turnouts.Turnout.__init__)(turnouts, id)   | Instantiates a turnout at the point we do not have any information on it.   |
|--------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [`set_state`](#dcc_ex_py.Turnouts.Turnout.set_state)(state)        | Requests that the turnout be set to the desired state.                      |

### Attributes

| [`turnouts`](#dcc_ex_py.Turnouts.Turnout.turnouts)               | An internal reference to our own turnouts so we can send commands from this object.                    |
|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [`id`](#dcc_ex_py.Turnouts.Turnout.id)                           | The id of this turnout.                                                                                |
| [`controlType`](#dcc_ex_py.Turnouts.Turnout.controlType)         | The method being used to control this turnout (Defaults to LCN until we are told otherwise.)           |
| [`thrown`](#dcc_ex_py.Turnouts.Turnout.thrown)                   | The state the turnout is currently in (Initializes to Closed).                                         |
| [`address`](#dcc_ex_py.Turnouts.Turnout.address)                 | The primary DCC address for this turnout if it using DCC control (default 0).                          |
| [`subaddress`](#dcc_ex_py.Turnouts.Turnout.subaddress)           | The DCC subaddress for this turnout if it is using DCC control.                                        |
| [`pin`](#dcc_ex_py.Turnouts.Turnout.pin)                         | The digital output pin used by this turnout if it is being controled either by a servo or digital pin. |
| [`thrown_position`](#dcc_ex_py.Turnouts.Turnout.thrown_position) | The pwm rate to use for the thrown position if this turnout is being controlled by a servo.            |
| [`closed_position`](#dcc_ex_py.Turnouts.Turnout.closed_position) | The pwm rate to use for the closed position if this turnout is being controlled by a servo.            |
| [`profile`](#dcc_ex_py.Turnouts.Turnout.profile)                 | The rate at which this turnout changes state if this turnout is being controlled by a servo.           |

#### \_set_state(state)

An internal notification when we recieve notice the pin state has changed from the command station.

* **Parameters:**
  **state** ([`TurnoutState`](dcc_ex_py.Helpers.TurnoutState.md#dcc_ex_py.Helpers.TurnoutState)) – The updated state of this digital pin.
* **Return type:**
  `None`

#### \_setup_dcc(address, subaddress)

An internal initialization function to add DCC information we learn after instantiation.

* **Parameters:**
  * **address** (`int`) – The primary DCC address of this turnout.
  * **subaddress** (`int`) – The subaddress for this turnout on it’s decoder.
* **Return type:**
  `None`

#### \_setup_lcn()

An internal initialization function to identify this turnout as part of LCN.

* **Return type:**
  `None`

#### \_setup_servo(pin, thrown_position, closed_position, profile)

An internal initialization function to add servo information we learn after instantiation.

* **Parameters:**
  * **pin** (`int`) – The digital pin used by this turnout.
  * **thrown_position** (`int`) – The PWM frequency to use when the turnout is thrown.
  * **closed_position** (`int`) – The PWM frequency to use when the turnout is closed.
  * **profile** ([`TurnoutProfiles`](dcc_ex_py.Helpers.TurnoutProfiles.md#dcc_ex_py.Helpers.TurnoutProfiles)) – Defines how quickly the turnout should be instructed to switch from one state to the other.
* **Return type:**
  `None`

#### \_setup_vpin(pin)

An internal initialization function to add digital pin information we learn after instantiation.

* **Parameters:**
  **pin** (`int`) – The digital pin used by this turnout.
* **Return type:**
  `None`

#### address *: `int`*

The primary DCC address for this turnout if it using DCC control (default 0).

#### closed_position *: `int`*

The pwm rate to use for the closed position if this turnout is being controlled by a servo.

#### controlType *: [`TurnoutControl`](dcc_ex_py.Helpers.TurnoutControl.md#dcc_ex_py.Helpers.TurnoutControl)*

The method being used to control this turnout (Defaults to LCN until we are told otherwise.)

#### id *: `int`*

The id of this turnout.

#### pin *: `int`*

The digital output pin used by this turnout if it is being controled either by a servo or digital pin.

#### profile *: [`TurnoutProfiles`](dcc_ex_py.Helpers.TurnoutProfiles.md#dcc_ex_py.Helpers.TurnoutProfiles)*

The rate at which this turnout changes state if this turnout is being controlled by a servo.

#### set_state(state)

Requests that the turnout be set to the desired state.

* **Parameters:**
  **state** ([`TurnoutState`](dcc_ex_py.Helpers.TurnoutState.md#dcc_ex_py.Helpers.TurnoutState)) – The state to set the turnout to.
* **Return type:**
  `None`

#### subaddress *: `int`*

The DCC subaddress for this turnout if it is using DCC control.

#### thrown *: [`TurnoutState`](dcc_ex_py.Helpers.TurnoutState.md#dcc_ex_py.Helpers.TurnoutState)*

The state the turnout is currently in (Initializes to Closed).

#### thrown_position *: `int`*

The pwm rate to use for the thrown position if this turnout is being controlled by a servo.

#### turnouts *: [`Turnouts`](dcc_ex_py.Turnouts.Turnouts.md#dcc_ex_py.Turnouts.Turnouts)*

An internal reference to our own turnouts so we can send commands from this object.
