# `configuration`

- An object that handles framework configuration options.

## Getters

| Name | Type | Default Value | Description |
| - | - | - | - |
| `scannerConfig` | `Object` | `{ acceptAllDevices: true }` | The scanner configuration that should be used by the framework when scanning for devices. For a list of available configuration options, see the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/requestDevice#parameters). |
| `deviceType` | [`typeof Device`](Device) | `Device` itself | The class that should be used by the framework when constructing a new device. |
| `ensureCompleteDeviceBluetoothInterface` | `Boolean` | `true` | Ensure that a device’s Bluetooth interface is complete? |
| `autoListenToNotifiableCharacteristics` | `Boolean` | `true` | Automatically listen to a device’s notifiable characteristics after they have been discovered? |

## Functions

### `restoreDefaults()`

- Instructs the framework to use the default configuration. See [Getters](#getters) for default values.

### `use([scannerConfig: Object, deviceType: typeof Device])`

- Instructs the framework to use the specified configuration.

- **Parameters**
	- (Optional) **`scannerConfig: Object`**: The `scannerConfig` to use. See [Getters](#getters) for a description.
	- (Optional) **`deviceType: typeof Device`**: The `deviceType` to use. See [Getters](#getters) for a description.

> Note: When using a custom `scannerConfig`, make sure that it is valid to prevent Web Bluetooth errors. Blu does not validate your configuration.

### `useScannerConfig(scannerConfig: Object)`

- Instructs the framework to use the specified `scannerConfig`.

- **Parameters**
	- **`scannerConfig: Object`**: The `scannerConfig` to use. See [Getters](#getters) for a description.

> Note: When using a custom `scannerConfig`, make sure that it is valid to prevent Web Bluetooth errors. Blu does not validate your configuration.

### `useDeviceType(deviceType: typeof Device)`

- Instructs the framework to use the specified `deviceType`.

- **Parameters**
	- **`deviceType: typeof Device`**: The `deviceType` to use. See [Getters](#getters) for a description.

### `set(configuration: Object)`

- Instructs the framework to use the specified configuration.

- **Parameters**
	- **`configuration: Object`**: The configuration to use. See “Properties” for all available configuration options.

- **Properties**
	- **`ensureCompleteDeviceBluetoothInterface: Boolean`**: See [Getters](#getters) for a description.
		- `true`: Attempts to connect a device are rejected when any of the described services, characteristics or descriptors from its `serviceDescriptions` are missing from the Bluetooth interface.
		- `false`: Attempts to connect a device are resolved, even when some of the described services, characteristics or descriptors from its `serviceDescriptions` are missing from the Bluetooth interface.
	- **`autoListenToNotifiableCharacteristics: Boolean`**: See [Getters](#getters) for a description.