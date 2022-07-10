# `BluError`

- A class used for constructing errors.

## Construction

```js
const error = new BluError(message: String[, underlyingError: Error])
```
- **Parameters**
	- **`message: String`**: The error message.
	- (Optional) **[`underlyingError: Error`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)**: An underlying error to append to this error.

## Extends

- [`Error`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)

## Usage examples

### Create a specific error
```js
class SpecificError extends BluError {}

// …
.catch(error => {
	throw new SpecificError("Something went wrong!", error)
})
```