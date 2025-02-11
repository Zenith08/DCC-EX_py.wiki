# dcc_ex_py.CVProgrammer.ExpectedCallback

### *class* dcc_ex_py.CVProgrammer.ExpectedCallback(expectedCmd, expectedArgs, callback)

Bases: `object`

Internal representation of a query that has been sent to the programming track and is expecting a callback.
All arguments are converted to ints before being sent.

* **Parameters:**
  * **expectedCmd** (`str`) – The character at the start of the response we are expecting. Other responses will be ignored.
  * **callback** (`Callable`[`...`, `None`]) – The callback command to invoke.

#### \_\_init_\_(expectedCmd, expectedArgs, callback)

### Methods

| [`__init__`](#dcc_ex_py.CVProgrammer.ExpectedCallback.__init__)(expectedCmd, expectedArgs, callback)   |    |
|--------------------------------------------------------------------------------------------------------|----|

### Attributes

| [`cmdKey`](#dcc_ex_py.CVProgrammer.ExpectedCallback.cmdKey)             | The first letter indicating the response we are expecting.        |
|-------------------------------------------------------------------------|-------------------------------------------------------------------|
| [`expectedArgs`](#dcc_ex_py.CVProgrammer.ExpectedCallback.expectedArgs) | The number of arguments expected to be received from the query.   |
| [`callback`](#dcc_ex_py.CVProgrammer.ExpectedCallback.callback)         | The callback that will be invoked when the response is retrieved. |

#### \_response_received(response)

Called when a given command is received, invokes the callback assigned.
Arguments converted to ints before being passed to the function.

* **Parameters:**
  **response** ([`DecodedCommand`](dcc_ex_py.Helpers.DecodedCommand.md#dcc_ex_py.Helpers.DecodedCommand)) – The full command that has been received.
* **Return type:**
  `bool`
* **Returns:**
  True if this callback consumes the command.

#### callback *: `Callable`[`...`, `None`]*

The callback that will be invoked when the response is retrieved.

#### cmdKey *: `str`*

The first letter indicating the response we are expecting.

#### expectedArgs *: `int`*

The number of arguments expected to be received from the query.
