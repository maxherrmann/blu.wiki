# `scanner`

- An object that handles Bluetooth device scanning.

## Functions

### `getDevice(): Promise<?Device, Error>`

- Displays the browser’s device chooser to the user.

- **Resolve**
  - **[`?Device`](Device)**: The selected device. `null` when no device was selected by the user or the device chooser was closed early.

> Note: The scanner will use `configuration.scannerConfig` to filter devices. Any selected device will be of the type that is set in `configuration.deviceType`.

### ⚠️ `getPairedDevices(): Promise<BluetoothDevice[], Error>`

> Experimental: Only available in some of the compatible browsers. For a list of supported browsers, see this [MDN compatibility table](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/getDevices#browser_compatibility).

- Get all paired devices that the browser is allowed to access. See this [MDN page](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/getDevices) for details.

- **Resolve**
  - **[`[BluetoothDevice]`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice)**: An array of paired Web Bluetooth [`BluetoothDevice`](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice)s.

## Usage examples

### Prompt the user to select a device named "My Device"

```js
const scannerConfig = {
	filters: [{ name: "My Device" }]
}

blu.configuration.useScannerConfig(scannerConfig)

scanner.getDevice()
.then(device => {
    if (device !== null) {
        // Do something with the device …
    }
    else {
        // No device selected or found …
    }
})
.catch(error => {
    console.error(error)
})
```