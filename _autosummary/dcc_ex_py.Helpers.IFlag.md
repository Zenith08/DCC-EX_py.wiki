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

| `real`                                                      | the real part of a complex number                    |
|-------------------------------------------------------------|------------------------------------------------------|
| `imag`                                                      | the imaginary part of a complex number               |
| `numerator`                                                 | the numerator of a rational number in lowest terms   |
| `denominator`                                               | the denominator of a rational number in lowest terms |
| [`INVERTED`](#dcc_ex_py.Helpers.IFlag.INVERTED)             |                                                      |
| [`DONT_RESTORE`](#dcc_ex_py.Helpers.IFlag.DONT_RESTORE)     |                                                      |
| [`DEFAULT_ACTIVE`](#dcc_ex_py.Helpers.IFlag.DEFAULT_ACTIVE) |                                                      |

#### DEFAULT_ACTIVE *= 4*

#### DONT_RESTORE *= 2*

#### INVERTED *= 1*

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
