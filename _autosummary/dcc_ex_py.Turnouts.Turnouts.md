# dcc_ex_py.Turnouts.Turnouts

### *class* dcc_ex_py.Turnouts.Turnouts(controller)

Bases: `object`

#### \_\_init_\_(controller)

### Methods

| [`__init__`](#dcc_ex_py.Turnouts.Turnouts.__init__)(controller)                                          |    |
|----------------------------------------------------------------------------------------------------------|----|
| [`command_received`](#dcc_ex_py.Turnouts.Turnouts.command_received)(command)                             |    |
| [`create_dcc_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_dcc_turnout)(id, linear_address)              |    |
| [`create_dcc_turnout_sub`](#dcc_ex_py.Turnouts.Turnouts.create_dcc_turnout_sub)(id, address, subaddress) |    |
| [`create_gpio_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_gpio_turnout)(id, pin)                       |    |
| [`create_servo_turnout`](#dcc_ex_py.Turnouts.Turnouts.create_servo_turnout)(id, pin, ...)                |    |
| [`delete_turnout`](#dcc_ex_py.Turnouts.Turnouts.delete_turnout)(id)                                      |    |
| [`refresh_turnouts`](#dcc_ex_py.Turnouts.Turnouts.refresh_turnouts)()                                    |    |
| [`set_turnout`](#dcc_ex_py.Turnouts.Turnouts.set_turnout)(id, state)                                     |    |

#### command_received(command)

* **Return type:**
  `None`

#### create_dcc_turnout(id, linear_address)

* **Return type:**
  `None`

#### create_dcc_turnout_sub(id, address, subaddress)

* **Return type:**
  `None`

#### create_gpio_turnout(id, pin)

* **Return type:**
  `None`

#### create_servo_turnout(id, pin, thrown_position, closed_position, profile)

* **Return type:**
  `None`

#### delete_turnout(id)

* **Return type:**
  `None`

#### refresh_turnouts()

* **Return type:**
  `None`

#### set_turnout(id, state)

* **Return type:**
  `None`
