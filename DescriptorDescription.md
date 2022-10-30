# `DescriptorDescription`

- A class that represents a description of a Bluetooth descriptor.

## Construction

```js
const descriptorDescription = new DescriptorDescription(
	uuid: String | Number[,
	identifier: ?String = null,
	name: String = "Unspecified Descriptor",
	type: typeof Descriptor = Descriptor]
)
```
- **Parameters**
	- **`uuid: String | Number`**: The described descriptor’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).
	- (Optional) **`identifier: ?String = null`**: The described descriptor’s identifier `null` if there is none.
    - (Optional) **`name: String = "Unspecified Descriptor"`**: The described descriptor’s name.
	- (Optional) **[`type: typeof Descriptor = Descriptor`](Descriptor)**: The [`Descriptor`](Descriptor) type that represents the described descriptor. Usually a class that extends [`Descriptor`](Descriptor).

## Properties

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` or `Number` | The described descriptor’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |
| `identifier` | `?String` | The described descriptor’s identifier. `null` if it has none. |
| `name` | `String` | The described descriptor’s name. |
| `type` | [`typeof Descriptor`](Descriptor) | The [`Descriptor`](Descriptor) type that represents the described descriptor. |

## Usage examples

### Describe a Client Characteristic Configuration Descriptor

```js
const descriptorDescription = new DescriptorDescription(
	0x2902,
	"clientCharacteristicConfigurationDescriptor",
	"Client Characteristic Configuration Descriptor",
	ClientCharacteristicConfigurationDescriptor // extends Descriptor
)
```