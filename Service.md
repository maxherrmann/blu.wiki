# `Service`

- A class that represents a Bluetooth service.

## Construction

```js
const service = new Service(
	device: Device,
	bluetoothService: BluetoothRemoteGATTService[,
	description: ServiceDescription]
)
```
- **Parameters**
	- **[`device: Device`](Device)**: The device that is associated with this service.
	- **[`bluetoothService: BluetoothRemoteGATTService`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTService)**: The original Web Bluetooth [`BluetoothRemoteGATTService`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTService).
	- (Optional) **[`description: ServiceDescription`](ServiceDescription)**: The service’s description. Can be omitted when there is no description.

## Extends

- [**`EventEmitter`**](EventEmitter)

## Properties

| Name | Type | Description |
| - | - | - |
| `device` | [`Device`](Device) | The device that is associated with this service. |
| `description` | [`?ServiceDescription`](ServiceDescription) | The service’s description. `undefined` if there is no description. |
| `characteristics` | [`Characteristic[]`](Characteristic) | The service’s characteristics that have been discovered. |
| `_bluetoothService` | [`BluetoothRemoteGATTService`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTService) | The original Web Bluetooth [`BluetoothRemoteGATTService`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTService). |

> Note: Custom characteristics (characteristics whose types are extensions of [`Characteristic`](Characteristic) and not [`Characteristic`](Characteristic) itself) are added as named properties once they have been discovered. The respective property will be named after the identifier specified in the characteristic’s [`CharacteristicDescription`](CharacteristicDescription).

## Getters

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` | The service’s UUID. |

## Functions

### `async onceReady()`

- Hook function that can be overridden by subclasses. Will be called asynchronously once the service is ready to use.