# dcc_ex_py.Helpers.DecodedCommand

### *class* dcc_ex_py.Helpers.DecodedCommand(command)

Bases: `object`

Represents a command that has been received from the server parsed into its components.

#### \_\_init_\_(command)

Parses the raw bytes received from the server into a command with arguments separated from the op code.

* **Parameters:**
  **command** (`bytes`) – The raw bytes of the command received.

### Methods

| [`__init__`](#dcc_ex_py.Helpers.DecodedCommand.__init__)(command)   | Parses the raw bytes received from the server into a command with arguments separated from the op code.   |
|---------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|

### Attributes

| [`raw_cmd`](#dcc_ex_py.Helpers.DecodedCommand.raw_cmd)         | The raw bytes of the command received.                                 |
|----------------------------------------------------------------|------------------------------------------------------------------------|
| [`str_command`](#dcc_ex_py.Helpers.DecodedCommand.str_command) | The decoded string of the command received.                            |
| [`command`](#dcc_ex_py.Helpers.DecodedCommand.command)         | The first character/op code of the command received.                   |
| [`args`](#dcc_ex_py.Helpers.DecodedCommand.args)               | The remaining arguments (without op code) sent by the command station. |

#### args *: `list`[`str`]*

The remaining arguments (without op code) sent by the command station.

#### command *: `str`*

The first character/op code of the command received.

#### raw_cmd *: `bytes`*

The raw bytes of the command received.

#### str_command *: `str`*

The decoded string of the command received.
