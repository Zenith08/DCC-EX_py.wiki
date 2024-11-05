# dcc_ex_py.Helpers.IFlag

### *class* dcc_ex_py.Helpers.IFlag(value, names=None, \*, module=None, qualname=None, type=None, start=1, boundary=None)

Bases: `IntFlag`

A helper enum to compose bit-flags for digital output configuration.
See DCC-EX documentation for more.

#### \_\_init_\_(\*args, \*\*kwds)

### Methods

| `conjugate`                                                       | Returns self, the complex conjugate of any int.                            |
|-------------------------------------------------------------------|----------------------------------------------------------------------------|
| `bit_length`()                                                    | Number of bits necessary to represent self in binary.                      |
| `bit_count`()                                                     | Number of ones in the binary representation of the absolute value of self. |
| `to_bytes`([length, byteorder, signed])                           | Return an array of bytes representing an integer.                          |
| `from_bytes`([byteorder, signed])                                 | Return the integer represented by the given array of bytes.                |
| `as_integer_ratio`()                                              | Return integer ratio.                                                      |
| [`__init__`](#dcc_ex_py.Helpers.IFlag.__init__)(\*args, \*\*kwds) |                                                                            |

### Attributes

| `real`                                                                            | the real part of a complex number                                    |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `imag`                                                                            | the imaginary part of a complex number                               |
| `numerator`                                                                       | the numerator of a rational number in lowest terms                   |
| `denominator`                                                                     | the denominator of a rational number in lowest terms                 |
| [`FORWARD_OPERATION`](#dcc_ex_py.Helpers.IFlag.FORWARD_OPERATION)                 | The pin operates normally, ON = High, OFF = Low.                     |
| [`INVERTED_OPERATION`](#dcc_ex_py.Helpers.IFlag.INVERTED_OPERATION)               | The pin is inverted, ON = Low, OFF = High.                           |
| [`RESTORE_STATE_ON_POWER_UP`](#dcc_ex_py.Helpers.IFlag.RESTORE_STATE_ON_POWER_UP) | The state of the pin is saved to EEPROM and is restored on power-up. |
| [`SET_STATE_ON_POWER_UP`](#dcc_ex_py.Helpers.IFlag.SET_STATE_ON_POWER_UP)         | The pin is set to a default state on power-up.                       |
| [`INACTIVE_ON_POWER_UP`](#dcc_ex_py.Helpers.IFlag.INACTIVE_ON_POWER_UP)           | The pin is set to OFF on power-up.                                   |
| [`ACTIVE_ON_POWER_UP`](#dcc_ex_py.Helpers.IFlag.ACTIVE_ON_POWER_UP)               | The pin is set to ON on power-up.                                    |

#### ACTIVE_ON_POWER_UP *= 4*

The pin is set to ON on power-up.

#### FORWARD_OPERATION *= 0*

The pin operates normally, ON = High, OFF = Low.

#### INACTIVE_ON_POWER_UP *= 0*

The pin is set to OFF on power-up.

#### INVERTED_OPERATION *= 1*

The pin is inverted, ON = Low, OFF = High.

#### RESTORE_STATE_ON_POWER_UP *= 0*

The state of the pin is saved to EEPROM and is restored on power-up.

#### SET_STATE_ON_POWER_UP *= 2*

The pin is set to a default state on power-up.

#### \_all_bits_ *= 7*

#### \_boundary_ *= 'keep'*

#### \_flag_mask_ *= 7*

#### \_generate_next_value_(start, count, last_values)

Generate the next value when not given.

name: the name of the member
start: the initial start value or None
count: the number of existing members
last_values: the last value assigned or None

#### \_inverted_ *= None*

#### \_singles_mask_ *= 7*
