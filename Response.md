# `Response`

- A class that represents a response from a Bluetooth characteristic.

## Construction

```js
const response = new Response([data: ?DataView])
```
- **Parameters**
	- (Optional) **[`data: ?DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)**: The response’s data. Can be either `undefined`, `null` or a [`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView).

## Static fields
| Name | Type | Description |
| - | - | - |
| `validatorFunction` | `Function(response: Response): Boolean = true` | A function that is used to validate incoming responses in order to match them to a given request. If it returns `true` the response is considered a matching response for the given request. If it returns `false` the response is considered to not be a match and is ignored. Returns `true` by default. |

> Note: The `validatorFunction` is mainly used to match requests and responses for [`Characteristic`](Characteristic) `request()` or `requestAll()`.

## Properties

| Name | Type | Description |
| - | - | - |
| `data` | [`?DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) | The response’s data. |

## Usage examples

### Construct a response from a [`DataView`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)

```js
const arrayBuffer = new ArrayBuffer(3)
const dataView = new DataView(arrayBuffer, 0)

dataView.setUint8(0, 0x00)
dataView.setUint8(1, 0x01)
dataView.setUint8(2, 0x02)

const response = new Response(dataView)
```

### Construct a response from `undefined`

```js
const response = new Response()
```