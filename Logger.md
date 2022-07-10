# `logger`

- An object that handles all logging.

## Properties

| Name | Type | Default Value | Description |
| - | - | - | - |
| `includeTimestamps` | `Boolean` | `false` | Include timestamps in every log message? |
| `includeLevelNames` | `Boolean` | `false` | Include the associated level name in every log message? |

## Getters

| Name | Type | Description |
| - | - | - |
| `isEnabled` | `Boolean` | Is logging enabled? |
| `target` | `Object` | The logging target. |

## Functions

### `enable()`

- Enable logging.
> Note: Logging is enabled by default.

### `disable()`

- Disable logging.

### `setPrefix(prefix: String)`

- Sets the custom prefix that is added to every log message.

- **Parameters**
	- **`prefix: String`**: The prefix.

### `setLevel(level: String)`

- Set the minimal log level. All messages with a lower level than this will be suppressed.

- **Parameters**
	- **`level: String`**: The minimal level to allow log messages for. Either `"debug"`, `"log"`, `"warn"` or `"error"`.

### `setTarget(consoleLike: Object)`

- Set the logging target.
> Note: The default logging target is `globalThis.console`.

- **Parameters**
	- **`consoleLike: Object`**: A console-like object that implements the following functions:
		- `debug(: String)`
		- `log(: String)`
		- `warn(: String)`
		- `error(: String)`

### `debug(message: Any[, origin: Any])`

- Log a debug message.

- **Parameters**
	- **`message: Any`**: The message.
	- (Optional) **`origin: Any`**: An origin that will be added to the log message.

### `log(message: Any[, origin: Any])`

- Log a generic message.

- **Parameters**
	- **`message: Any`**: The message.
	- (Optional) **`origin: Any`**: An origin that will be added to the log message.


### `warn(message: Any[, origin: Any])`

- Log a warning message.

- **Parameters**
	- **`message: Any`**: The message.
	- (Optional) **`origin: Any`**: An origin that will be added to the log message.


### `error(message: Any[, origin: Any])`

- Log an error message.

- **Parameters**
	- **`message: Any`**: The message.
	- (Optional) **`origin: Any`**: An origin that will be added to the log message.

## Usage examples

### Only log errors to a custom console
```js
logger.includeLevelNames = true

logger.setTarget(myConsole)
logger.setLevel("error")

logger.log("Hello world!")
logger.warn("Warning!")
logger.error("Error!")

/**
 * Expected output:
 * "[error] Error!"
 */
```