# `bluetooth`

- An object that handles Bluetooth-related events and functionality.

## Extends

- [**`EventEmitter`**](EventEmitter) (In strict mode)

## Events

| Channel | Payload | Description |
| - | - | - |
| `bluetooth-enabled` | | Bluetooth has been enabled. |
| `bluetooth-disabled` | | Bluetooth has been disabled. |
| `device-connected` | [`Device`](Device) | A device has been connected. |
| `device-connection-lost` | [`Device`](Device) | The connection to a connected device has been lost. |
| `device-disconnected` | [`Device`](Device) | A connected device has been disconnected. |

## Getters

| Name | Type | Description |
| - | - | - |
| `isSupported` | `Boolean` | Is Bluetooth supported on this device? |
| `isDataTransferLoggingEnabled` | `Boolean` | Is Bluetooth data transfer logging enabled? |
| `connectedDevices` | `Device[]` | A list of devices that are connected. |
| `connectedDevice` | `?Device` | The device that was connected last. `null` if there is no device connected. |

## Functions

### `isAvailable(): Promise<Boolean>`
- Indicates the current availability of Bluetooth.

- **Resolve**
	- **`Boolean`**: Is Bluetooth available?

### `enableDataTransferLogging()`
- Enables Bluetooth data transfer logging.

### `disableDataTransferLogging()`
- Disables Bluetooth data transfer logging.