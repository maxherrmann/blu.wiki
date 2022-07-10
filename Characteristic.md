# `Characteristic`

- A class that represents a Bluetooth characteristic.

## Construction

```js
const characteristic = new Characteristic(
	service: Service,
	bluetoothCharacteristic: BluetoothRemoteGATTCharacteristic[,
	description: CharacteristicDescription]
)
```
- **Parameters**
	- **[`service: Service`](Service)**: The service that is associated with this characteristic.
	- **[`bluetoothCharacteristic: BluetoothRemoteGATTCharacteristic`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic)**: The original Web Bluetooth [`BluetoothRemoteGATTCharacteristic`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic).
	- (Optional) **[`description: ?CharacteristicDescription`](CharacteristicDescription)**: The characteristic’s description. Can be omitted when there is no description.

## Extends

- [**`EventEmitter`**](EventEmitter)

## Events

| Channel | Payload | Description |
| - | - | - |
| `notification` | Response* | A notification has been received. |

\*) *The payload will be of the type that is set in `Characteristic.responseType`.*

## Properties

| Name | Type | Description |
| - | - | - |
| `service` | [`Service`](Service) | The service that is associated with this characteristic. |
| `description` | [`?CharacteristicDescription`](CharacteristicDescription) | The characteristic’s description. `undefined` if there is no description. |
| `properties` | [`CharacteristicProperties`](CharacteristicProperties) | The characteristic’s properties. |
| `responseType` | [`typeof Response`](Response) | The characteristic’s default response type. Defaults to [`Response`](Response) itself. |
| `_bluetoothCharacteristic` | [`BluetoothRemoteGATTCharacteristic`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic) | The original Web Bluetooth [`BluetoothRemoteGATTCharacteristic`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic). |

> Note: Custom descriptors (descriptors whose types are extensions of [`Descriptor`](Descriptor) and not [`Descriptor`](Descriptor) itself) are added as named properties once they have been discovered. The respective property will be named after the identifier specified in the descriptor’s [`DescriptorDescription`](DescriptorDescription).

## Getters

| Name | Type | Description |
| - | - | - |
| `uuid` | `String` | The characteristic’s UUID. |
| `value` | [`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) | The characteristic’s cached value. See the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothRemoteGATTCharacteristic/value) for details. |
| `hasExpectedProperties` | `?Boolean` | Does the characteristic’s properties match the expected properties according to the characteristic’s description? `undefined` if there is no description. |

## Functions

### `async onceReady()`

- Hook function that can be overridden by subclasses. Will be called asynchronously once the characteristic is ready to use.

### `readValue(): Promise<DataView, Error>`

- Read the characteristic’s value.

- **Resolve**
	- **[`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)**: The characteristic’s value.

### `read(responseProperty: String): Promise<Any, Error>`

- Read a value from the characteristic’s response.

- **Parameters**
	- **`responseProperty: String`**: The property to read from the characteristic’s response. Must be a property that is present on `Characteristic.responseType`.

- **Resolve**
	- **`Any`**: The requested value.

### `write(value: TypedArray | Number[] | Number[, withoutResponse: Boolean = false]): Promise<, Error>`

- Write the characteristic’s value.

- **Parameters**
	- **`value: TypedArray | Number[] | Number`**: The value to write. Can be either a [`TypedArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray), an array of `Number` or a `Number`.
	- (Optional) **`withoutResponse: Boolean = false`**: Write without response?

### `request(request: Request, timeout: ?Number = 5000): Promise<Response, Error>`

- Send a request to the characteristic.

- **Parameters**
	- **[`request: Request`](Request)**: The request to send.
	- **`timeout: ?Number`**: The time in milliseconds after which the request should time out if no response is received. Can be `null` or `undefined` if there should not be any timeout. `5000` by default.

- **Resolve**
	- **[`Response`](Response)**: The characteristic’s response.
	> Note: The characteristic’s response will be of the type that is set in `request.responseType`. If the response passes validation as defined in `Response.validatorFunction`, the returned `Promise` is resolved.

### `requestAll(requests: Request[], timeout: ?Number = 5000]): Promise<Response[], Error>`

- Send multiple requests to the characteristic.

- **Parameters**
	- **[`requests: Request[]`](Request)**: The requests to send.
	- **`timeout: ?Number`**: The time in milliseconds after which the request should time out if no response is received. Can be `null` or `undefined` if there should not be any timeout. `5000` by default.

- **Resolve**
	- **[`Response[]`](Response)**: The characteristic’s responses.
	> Note: Each of the characteristic’s responses will be of the type that is set in their associated request’s `responseType`. If each of the responses passes validation as defined in their respective `Response.validatorFunction`, the returned `Promise` is resolved.

### `startListeningForNotifications()`

- Start listening for notifications. Only available on notifiable characteristics.
> Note: If the characteristic is notifiable and [`configuration.autoListenToNotifiableCharacteristics`](configuration) is `true`, it will automatically be listened to after discovery.

### `stopListeningForNotifications()`

- Stop listening for notifications. Only available on notifiable characteristics.