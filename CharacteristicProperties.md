# `CharacteristicProperties`

- A class that represents the properties of a Bluetooth characteristic.

## Construction

```js
const characteristicProperties = new CharacteristicProperties(
	bluetoothCharacteristicProperties: BluetoothCharacteristicProperties
)
```
- **Parameters**
	- **[`bluetoothCharacteristicProperties: BluetoothCharacteristicProperties`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothCharacteristicProperties)**: The original Web Bluetooth [`BluetoothCharacteristicProperties`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothCharacteristicProperties).

## Properties

| Name | Type | Description |
| - | - | - |
| `read` | `Boolean` | The characteristic is readable. |
| `write` | `Boolean` | The characteristic is writable. |
| `writeWithoutResponse` | `Boolean` | The characteristic is writable without response. |
| `notify` | `Boolean` | The characteristic is notifiable. |
| `isListening`* | `Boolean` | The characteristic is currently listening to notifications. |

\*) *Only available when `CharacteristicProperties.notify` is `true`.*

## Getters

| Name | Type | Description |
| - | - | - |
| `string` | `String` | The characteristic properties’s string representation. |

## Functions

### `toString(): String`

- Get the characteristic properties’s string representation.

## String representation

The string representation uses the following indicators:

| Indicator | Description
| - | - |
| `R` | `read` is `true` |
| `W` | `write` is `true` |
| `w` | `writeWithoutResponse` is `true` |
| `N` | `notify` is `true` |

### Examples

- `R--N` indicates that a characteristic is readable and notifiable.
- `--w-` indicates that a characteristic is writable without response.