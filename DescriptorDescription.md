# `DescriptorDescription`

- A class that describes a Bluetooth descriptor.

## Construction

```js
const descriptorDescription = new DescriptorDescription(
	name: String,
	identifier: String,
	type: Descriptor,
	uuid: String | Number
)
```
- **Parameters**
	- **`name: String`**: The descriptor’s name.
	- **`identifier: String`**: The descriptor’s identifier.
	- **[`type: Descriptor`](Descriptor)**: The [`Descriptor`](Descriptor) type that represents the descriptor. Usually a class that extends [`Descriptor`](Descriptor).
	- **`uuid: String | Number`**: The descriptor’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).

## Properties

| Name | Type | Description |
| - | - | - |
| `name` | `String` | The descriptor’s name. |
| `type` | [`Descriptor`](Descriptor) | The [`Descriptor`](Descriptor) type that represents the descriptor. |
| `uuid` | `String` or `Number` | The descriptor’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |

## Usage examples

### Describe a Client Characteristic Configuration Descriptor

```js
const descriptorDescription = new DescriptorDescription(
	"Client Characteristic Configuration Descriptor",
	"clientCharacteristicConfigurationDescriptor",
	ClientCharacteristicConfigurationDescriptor, // extends Descriptor
	0x2902
)
```