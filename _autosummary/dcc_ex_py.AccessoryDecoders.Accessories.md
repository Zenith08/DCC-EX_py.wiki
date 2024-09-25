# dcc_ex_py.AccessoryDecoders.Accessories

### *class* dcc_ex_py.AccessoryDecoders.Accessories(controller)

Bases: `object`

Wraps control of DCC-EX accessory decoder control.
Accessory Decoders are those that are connected to the track but do not control locomotives. Their addressing scheme and commands are different than locomotives.

#### \_\_init_\_(controller)

Instantiated by the DCCEX Instance

* **Parameters:**
  **controller** (`Any`) – The DCCEX object that this instance controls.

### Methods

| [`__init__`](#dcc_ex_py.AccessoryDecoders.Accessories.__init__)(controller)                                                   | Instantiated by the DCCEX Instance                                                 |
|-------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [`set_accessory_decoder`](#dcc_ex_py.AccessoryDecoders.Accessories.set_accessory_decoder)(linear_address, state)              | Sets an accessory decoder to be ON or OFF based on a given Linear Address.         |
| [`set_accessory_decoder_subaddress`](#dcc_ex_py.AccessoryDecoders.Accessories.set_accessory_decoder_subaddress)(address, ...) | Sets an accessory decoder to be ON or OFF based on a given Address and Subaddress. |

#### set_accessory_decoder(linear_address, state)

Sets an accessory decoder to be ON or OFF based on a given Linear Address. See DCCEX Documentation for more.

* **Parameters:**
  * **linear_address** (`int`) – The linear address of the accessory decoder + channel combination to set.
  * **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to set the decoder to be ON or OFF.
* **Return type:**
  `None`

#### set_accessory_decoder_subaddress(address, subaddress, state)

Sets an accessory decoder to be ON or OFF based on a given Address and Subaddress. See DCCEX Documentation for more.

* **Parameters:**
  * **address** (`int`) – The non-linear address of the accessory decoder + channel combination to set.
  * **subaddress** (`int`) – For accessory decoders with multiple functions, subaddress chooses the function within the decoder.
  * **state** ([`ActiveState`](dcc_ex_py.Helpers.ActiveState.md#dcc_ex_py.Helpers.ActiveState)) – Whether to set the decoder to be ON or OFF.
* **Return type:**
  `None`
