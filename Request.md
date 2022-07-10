# `Request`

- A class that represents a request to a Bluetooth characteristic.

## Construction

```js
const request = new Request(data: TypedArray | Number[])
```
- **Parameters**
	- **`data: TypedArray | Number[]`**: The request’s data. Can be either a [`TypedArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray) or an array of `Number`.

## Properties

| Name | Type | Description |
| - | - | - |
| `responseType` | [`typeof Response`](Response) | The request’s response type. This type will be used to construct the response to this request. Defaults to [`Response`](Response) itself. |
| `data` | [`TypedArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray) | The request’s data. |

## Usage examples

### Construct a request from a [`TypedArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)

```js
const request = new Request(new Uint8Array([0x00, 0x01, 0x02]))
```

### Construct a request from multiple `Number`s

```js
const request = new Request(0x00, 0x01, 0x02)
```