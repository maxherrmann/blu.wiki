# `ServiceDescription`

- A class that represents a description of a Bluetooth service.

## Construction

```js
const serviceDescription = new ServiceDescription(
	uuid: String | Number[,
	identifier: ?String = null,
	name: String = "Unspecified Service",
	type: typeof Service = Service,
	characteristics: CharacteristicDescription[] = []]
)
```
- **Parameters**
	- **`uuid: String | Number`**: The described service’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).
	- (Optional) **`identifier: ?String = null`**: The described service’s identifer. `null` if there is none.
	- (Optional) **`name: String = "Unspecified Service"`**: The described service’s name.
	- (Optional) **[`type: typeof Service = Service`](Service)**: The [`Service`](Service) type that represents the described service. Usually a class that extends [`Service`](Service).
	- (Optional) **[`characteristics: CharacteristicDescription[] = []`](CharacteristicDescription)**: The descriptions for the described service’s characteristics.

## Properties

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` or `Number` | The described service’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |
| `identifier` | `?String` | The described service’s identifier. `null` if it has none. |
| `name` | `String` | The described service’s name. |
| `type` | [`typeof Service`](Service) | The [`Service`](Service) type that represents the described service. |
| `characteristics` | [`CharacteristicDescription[]`](CharacteristicDescription) | The descriptions for the described service’s characteristics. |

## Usage examples

### Describe a Battery Service

```js
const serviceDescription = new ServiceDescription(
	0x180F,
	"batteryService",
	"Battery Service",
	BatteryService, // extends Service
	[
		new CharacteristicDescription(
			0x2A19,
			"batteryLevelCharacteristic",
			"Battery Level Characteristic",
			BatteryLevelCharacteristic, // extends Characteristic
			[], // No descriptors
			"R--N" // R = Readable, N = Notifiable
		)
	]
)
```