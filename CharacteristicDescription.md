# `CharacteristicDescription`

- A class that represents a description of a Bluetooth characteristic.

## Construction

```js
const characteristicDescription = new CharacteristicDescription(
	uuid: String | Number[,
	identifier: ?String = null,
	name: String = "Unspecified Characteristic",
	type: typeof Characteristic = Characteristic,
	descriptors: DescriptorDescription[] = [],
	expectedIndicators: ?String = null]
)
```
- **Parameters**
    - **`uuid: String | Number`**: The described characteristic’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).
	- (Optional) **`identifier: ?String = null`**: The described characteristic’s identifer. `null` if there is none.
	- (Optional) **`name: String = "Unspecified Characteristic"`**: The described characteristic’s name.
	- (Optional) **[`type: typeof Characteristic = Characteristic`](Characteristic)**: The [`Characteristic`](Characteristic) type that represents the described characteristic. Usually a class that extends [`Characteristic`](Characteristic).
	- (Optional) **[`descriptors: DescriptorDescription[] = []`](DescriptorDescription)**: The descriptions for the described characteristic’s descriptors.
	- (Optional) **`expectedIndicators: ?String = null`**: The described characteristic’s expected indicators in the format of the [`CharacteristicProperties`’s String Representation](CharacteristicProperties#string-representation). `null` if there are no expected indicators.

## Properties

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` or `Number` | The described characteristic’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |
| `identifier` | `?String` | The described characteristic’s identifier. `null` if it has none. |
| `name` | `String` | The described characteristic’s name. |
| `type` | [`typeof Characteristic`](Characteristic) | The [`Characteristic`](Characteristic) type that represents the described characteristic. |
| `descriptors` | [`DescriptorDescription[]`](DescriptorDescription) | The descriptions for the described characteristic’s descriptors. |
| `expectedIndicators` | `?String` | The described characteristic’s expected indicators in the format of the [`CharacteristicProperties`’s String Representation](CharacteristicProperties#string-representation). `null` if there are no expected indicators. |

## Usage examples

### Describe a Battery Level Characteristic

```js
const characteristicDescription = new CharacteristicDescription(
	0x2A19,
	"batteryLevelCharacteristic",
	"Battery Level Characteristic",
	BatteryLevelCharacteristic, // extends Characteristic
	[], // No descriptors
	"R--N" // R = Readable, N = Notifiable
)
```