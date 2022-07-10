# `ServiceDescription`

- A class that describes a Bluetooth service.

## Construction

```js
const serviceDescription = new ServiceDescription(
	name: String,
	identifier: String,
	type: Service,
	uuid: String | Number,
	characteristics: CharacteristicDescription[]
)
```
- **Parameters**
  - **`name: String`**: The service’s name.
  - **[`type: Service`](Service)**: The [`Service`](Service) type that represents the service. Usually a class that extends [`Service`](Service).
  - **`uuid: String | Number`**: The service’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`).
  - **[`characteristics: CharacteristicDescription[]`](CharacteristicDescription)**: The descriptions for the service’s characteristics.

## Properties

| Name | Type | Description |
| - | - | - |
| `name` | `String` | The service’s name. |
| `identifier` | `String` | The service’s identifier. |
| `type` | [`Service`](Service) | The [`Service`](Service) type that represents the service. |
| `uuid` | `String` or `Number` | The service’s UUID (`String`), UUID alias (`Number`) or [recognized standard name](https://www.bluetooth.com/specifications/assigned-numbers/) (`String`). |
| `characteristics` | [`CharacteristicDescription[]`](CharacteristicDescription) | The descriptions for the service’s characteristics. |

## Usage examples

### Describe a Battery Service

```js
const serviceDescription = new ServiceDescription(
	"Battery Service",
	"batteryService",
	BatteryService, // extends Service
	0x180F,
	[
		new CharacteristicDescription(
			"Battery Level Characteristic",
			"batteryLevelCharacteristic",
			BatteryLevelCharacteristic, // extends Characteristic
			0x2A19,
			[], // No descriptors
			"R--N" // R = Readable, N = Notifiable
		)
	]
)
```