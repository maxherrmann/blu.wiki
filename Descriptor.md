# `Descriptor`

- A class that represents a Bluetooth descriptor.

## Construction

```js
const descriptor = new Descriptor(
	characteristic: Characteristic,
	bluetoothDescriptor: BluetoothRemoteGATTDescriptor[,
	description: DescriptorDescription]
)
```
- **Parameters**
	- **[`characteristic: Characteristic`](Characteristic)**: The characteristic that is associated with this descriptor.
	- **[`bluetoothDescriptor: BluetoothRemoteGATTDescriptor`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTDescriptor)**: The original Web Bluetooth [`BluetoothRemoteGATTDescriptor`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTDescriptor).
	- (Optional) **[`description: DescriptorDescription`](DescriptorDescription)**: The descriptor’s description. Can be omitted when there is no description.

## Properties

| Name | Type | Description |
| - | - | - |
| `characteristic` | [`Characteristic`](Characteristic) | The characteristic that is associated with this descriptor. |
| `description` | [`?DescriptorDescription`](DescriptorDescription) | The descriptor’s description. `undefined` if there is no description. |
| `responseType` | [`typeof Response`](Response) | The descriptor’s default response type. Defaults to [`Response`](Response) itself. |
| `_bluetoothDescriptor` | [`BluetoothRemoteGATTDescriptor`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTDescriptor) | The original Web Bluetooth [`BluetoothRemoteGATTDescriptor`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTDescriptor). |

## Getters

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` | The descriptor’s UUID. |
| `value` | [`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) | The descriptor’s cached value. See the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTDescriptor/value) for details. |

## Functions

### `async onceReady()`

- Hook function that can be overridden by subclasses. Will be called asynchronously once the descriptor is ready to use.

### `readValue(): Promise<DataView, Error>`

- Read the descriptor’s value.

- **Resolve**
	- **[`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)**: The descriptor’s value.

### `read(responseProperty: String): Promise<Any, Error>`

- Read a value from the descriptor’s response.

- **Parameters**
	- **`responseProperty: String`**: The property to read from the descriptor’s response. Must be a property that is present on `Descriptor.responseType`.

- **Resolve**
	- **`Any`**: The requested value.

### `write(value: TypedArray | Number[] | Number): Promise<, Error>`

- Write the descriptor’s value.

- **Parameters**
	- **`value: TypedArray | Number[] | Number`**: The value to write. Can be either a [`TypedArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray), an array of `Number` or a `Number`.