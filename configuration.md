# `configuration`

- An object that handles framework configuration options.

## Getters

| Name | Type | Default Value | Description |
| - | - | - | - |
| `scannerConfig` | `Object` | `{ acceptAllDevices: true }` | The scanner configuration that should be used by the framework when scanning for devices. For a list of available configuration options, see the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/requestDevice#parameters). |
| `deviceType` | [`typeof Device`](Device) | `Device` itself | The class that should be used by the framework when constructing a new device. |
| `autoListenToNotifiableCharacteristics` | `Boolean` | `true` | Automatically listen to notifiable characteristics after they have been discovered? |

## Functions

### `use([scannerConfig: Object, deviceType: typeof Device])`

- Instructs the framework to use the specified configuration.

- **Parameters**
	- (Optional) **`scannerConfig: Object`**: The `scannerConfig` to use. See [Getters](#getters).
	- (Optional) **`deviceType: typeof Device`**: The `deviceType` to use. See [Getters](#getters).

> Note: When using a custom `scannerConfig`, make sure that it is valid to prevent Web Bluetooth errors. Blu does not validate your configuration.

### `useScannerConfig(scannerConfig: Object)`

- Instructs the framework to use the specified `scannerConfig`.

- **Parameters**
	- **`scannerConfig: Object`**: The `scannerConfig` to use. See [Getters](#getters).

> Note: When using a custom `scannerConfig`, make sure that it is valid to prevent Web Bluetooth errors. Blu does not validate your configuration.

### `useDeviceType(deviceType: typeof Device)`

- Instructs the framework to use the specified `deviceType`.

- **Parameters**
	- **`deviceType: typeof Device`**: The `deviceType` to use. See [Getters](#getters).

### `setAutoListenToNotifiableCharacteristics(value: Boolean)`

- Instructs the framework to, or not to, automatically listen to notifiable characteristics after they have been discovered.

- **Parameters**
	- **`value: Boolean`**: Automatically listen to notifiable characteristics after they have been discovered? See [Getters](#getters).