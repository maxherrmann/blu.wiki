# `CharacteristicDescription`

- A class that describes a Bluetooth characteristic.

## Construction

```js
const characteristicDescription = new CharacteristicDescription(
	name: String,
	identifier: String,
	type: Service,
	uuid: String | Number,
	descriptors: DescriptorDescription[][,
	expectedIndicators: String]
)
```
- **Parameters**
	- **`name: String`**: The characteristic’s name.
	- **`identifier: String`**: The characteristic’s identifier.
	- **[`type: Characteristic`](Characteristic)**: The [`Characteristic`](Characteristic) type that represents the characteristic. Usually a class that extends [`Characteristic`](Characteristic).
	- **`uuid: String | Number`**: The service’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).
	- **[`descriptors: DescriptorDescription[]`](DescriptorDescription)**: The descriptions for the characteristic’s descriptors.
	- (Optional) **`expectedIndicators: String`**: The characteristic’s expected indicators in the format of the [`CharacteristicProperties`’s String Representation](CharacteristicProperties#string-representation).

## Properties

| Name | Type | Description |
| - | - | - |
| `name` | `String` | The characteristic’s name. |
| `type` | [`Characteristic`](Characteristic) | The [`Characteristic`](Characteristic) type that represents the characteristic. |
| `uuid` | `String` or `Number` | The characteristic’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |
| `descriptors` | [`DescriptorDescription[]`](DescriptorDescription) | The descriptions for the characteristic’s descriptors. |
| `expectedIndicators` | `?String` | The characteristic’s expected indicators in the format of the [`CharacteristicProperties`’s String Representation](CharacteristicProperties#string-representation). `undefined` if not specified. |

## Usage examples

### Describe a Battery Level Characteristic

```js
const characteristicDescription = new CharacteristicDescription(
	"Battery Level Characteristic",
	"batteryLevelCharacteristic",
	BatteryLevelCharacteristic, // extends Characteristic
	0x2A19,
	[], // No descriptors
	"R--N" // R = Readable, N = Notifiable
)
```