# `Device`

- A class that represents a Bluetooth Low Energy device.

## Construction

```js
const device = new Device(bluetoothDevice: BluetoothDevice)
```
- **Parameters**
	- **[`bluetoothDevice: BluetoothDevice`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice)**: A Web Bluetooth [`BluetoothDevice`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice) that represents this device.

## Extends

- [**`EventEmitter`**](EventEmitter) (In strict mode)

## Events

| Channel | Payload | Description |
| - | - | - |
| ⚠️ `advertised` | [`BluetoothAdvertisingData`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothAdvertisingData) | The device has been advertised. |
| `connected` | | The device has been connected. |
| `connection-lost` | | The connection to the device has been lost. |
| `disconnected` | | The device has been disconnected. |
> Experimental: The `advertised` event is only available in some of the compatible browsers. For a list of supported browsers, see this [MDN compatibility table](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/getDevices#browser_compatibility).

## Properties

| Name | Type | Description |
| - | - | - |
| `id` | [`BluetoothDevice.id`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice/id) | The device’s unique identifier. |
| `name` | [`BluetoothDevice.name`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice/name) | The device’s name. |
| `services` | [`Service[]`](Service) | The device’s services that have been discovered. |
| `serviceDescriptions` | [`ServiceDescription[]`](ServiceDescription) | The descriptions for the device’s services. `[]` by default. |
| `_bluetoothDevice` | [`BluetoothDevice`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice) | The original Web Bluetooth [`BluetoothDevice`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice). |

> Note: Custom services (services whose types are extensions of [`Service`](Service) and not [`Service`](Service) itself) are added as named properties once they have been discovered. The respective property will be named after the identifier specified in the service’s [`ServiceDescription`](ServiceDescription).

## Getters

| Name | Type | Description |
| - | - | - |
| `isConnected` | `Boolean` | Is the device connected? |
| `characteristics` | [`Characteristic[]`](Characteristic) | The device’s characteristics that have been discovered. |

## Functions

### `async onceReady()`

- Hook function that can be overridden by subclasses. Will be called asynchronously once the device is ready to use, i.e. right before the `connected` event is emitted and the call to `connect()` is resolved.

### `connect(ensureCompleteBluetoothInterface: Boolean = true): Promise<, Error>`

- Connect the device.

- **Parameters**
	- **`ensureCompleteBluetoothInterface: Bool`**: Ensure that the device’s interface is complete? `true` by default.
    	- `true`: Attempts to connect are rejected when any of the described services, characteristics or descriptors from `serviceDescriptions` are missing from the device’s Bluetooth interface.
    	- `false`: An incomplete Bluetooth interface, i.e. an interface that misses all or some of the described services, characteristics or descriptors from `serviceDescriptions`, is accepted.

### `disconnect(): Promise<, Error>`

- Disconnect the device.

### `performGATTOperation(callback: Function): Promise<Any, Error>`

- Perform a GATT operation. The requested GATT operation in `callback` will be queued and executed once the device is ready to perform a new GATT operation. If no response is received from the device within a specific time, the returned `Promise` will reject with a `GATTOperationError`.
- Usually only used internally by the framework itself.

## Usage examples

### Create a custom device
```js
class MyDevice extends Device {
	serviceDescriptions = [ /* … */ ]

	// Optional constructor.
	// If it does not implement anything, you can remove it.
	constructor(bluetoothDevice) {
		super(bluetoothDevice)

		/* … */
	}

	/* … */
}
```