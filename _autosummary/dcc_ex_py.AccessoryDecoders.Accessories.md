# dcc_ex_py.AccessoryDecoders.Accessories

### *class* dcc_ex_py.AccessoryDecoders.Accessories(controller)

Bases: `object`

Accessory Decoders are those that are connected to the track but do not control locomotives. Their addressing scheme and commands are different than locomotives.

#### \_\_init_\_(controller)

Called by the DCCEX Instance to instantiate this helper object.

### Methods

| [`__init__`](#dcc_ex_py.AccessoryDecoders.Accessories.__init__)(controller)                                                   | Called by the DCCEX Instance to instantiate this helper object.                    |
|-------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [`set_accessory_decoder`](#dcc_ex_py.AccessoryDecoders.Accessories.set_accessory_decoder)(linear_address, state)              | Sets an accessory decoder to be ON or OFF based on a given Linear Address.         |
| [`set_accessory_decoder_subaddress`](#dcc_ex_py.AccessoryDecoders.Accessories.set_accessory_decoder_subaddress)(address, ...) | Sets an accessory decoder to be ON or OFF based on a given Address and Subaddress. |

#### set_accessory_decoder(linear_address, state)

Sets an accessory decoder to be ON or OFF based on a given Linear Address. See DCCEX Documentation for more.

* **Parameters:**
  * **linear_address** (`int`) – The linear address of the accessory decoder + channel combination to set.
  * **state** (`ActiveState`) – Whether to set the decoder to be ON or OFF.
* **Return type:**
  `None`

#### set_accessory_decoder_subaddress(address, subaddress, state)

Sets an accessory decoder to be ON or OFF based on a given Address and Subaddress. See DCCEX Documentation for more.

* **Parameters:**
  * **address** (*int*) – The non-linear address of the accessory decoder + channel combination to set.
  * **subaddress** (*int*) – For accessory decoders with multiple functions, subaddress chooses the function within the decoder.
  * **state** (*ActiveState*) – Whether to set the decoder to be ON or OFF.
* **Return type:**
  `None`
