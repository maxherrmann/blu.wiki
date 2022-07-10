# `EventEmitter`

- A class used for handling events.

## Construction

```js
const eventEmitter = new EventEmitter(strictMode: Boolean = false)
```
- **Parameters**
	- **`strictMode: Boolean`**: Should the event emitter be initialized in strict mode? `false` by default. Strict mode prevents the dynamic addition of new channels. When strict mode is active, new channels must be added with `EventEmitter.addChannel()` before they can be used.

## Functions

### `emit(channel: String[, ...payload: Any])`

- Emit an event.

- **Parameters**
	- **`channel: String`**: The channel to emit the event on.
	- (Optional) **`...payload: Any`**: The payload to forward to the callback.

### `on(channel: String, callback: Function([...payload: Any]))`

- Permanently listen for events on the specified channel.

- **Parameters**
	- **`channel: String`**: The channel to listen to.
	- **`callback: Function([...payload: Any])`**: The listener function that should be called when the event occurs. Receives the payload defined in `EventEmitter.emit()`.

### `once(channel: String, callback: Function([...payload: Any]))`

- Listen for the next event on the specified channel.

- **Parameters**
	- **`channel: String`**: The channel to listen to.
	- **`callback: Function([...payload: Any])`**: The listener function that should be called when the event occurs. Receives the payload defined in `EventEmitter.emit()`.

### `muteChannel(channel: String)`

- Mute the specified channel. While a channel is muted, it does not receive any events.

- **Parameters**
	- **`channel: String`**: The channel to mute.

### `unmuteChannel(channel: String)`

- Un-mute the specified channel. While a channel is muted, it does not receive any events.

- **Parameters**
	- **`channel: String`**: The channel to un-mute.

### `off(channel: String, callback: Function([...payload: Any]))`

- Remove a registered listener from the specified channel.

- **Parameters**
	- **`channel: String`**: The channel to remove the listener from.
	- **`callback: Function([...payload: Any])`**: The listener function that should be removed.

### `addChannel(channel: String)`

- Add the specified channel. Usually only used in strict mode.

- **Parameters**
	- **`channel: String`**: The channel to add.

### `removeChannel(channel: String)`

- Remove the specified channel. Usually only used in strict mode.

- **Parameters**
	- **`channel: String`**: The channel to remove.

### `removeAllListeners([channel: String])`

- Remove all registered listeners for the specified channel.

- **Parameters**
	- (Optional) **`channel: String`**: The channel to remove the listeners from. Listeners from all channels will be removed when omitted.

## Usage examples

### Event listener registration and event emission
```js
const eventEmitter = new EventEmitter()

eventEmitter.on("ping", value => {
	console.log("Received: " + value)
})

eventEmitter.emit("ping", "pong")

/**
 * Expected output:
 * "Received: pong"
 */
```

### Multiple payload parameters, strict mode and muting
```js
const eventEmitter = new EventEmitter(true)

eventEmitter.addChannel("message")

eventEmitter.on("message", (prefix, message) => {
	console.log(prefix + message)
})

setInterval(() => {
	eventEmitter.emit("message", "[Message] ", "Hello world!")
}, 1000)

setTimeout(() => {
	eventEmitter.muteChannel("message")
}, 4000)

/**
 * Expected output:
 * "[Message] Hello world!"
 * "[Message] Hello world!"
 * "[Message] Hello world!"
 */
```