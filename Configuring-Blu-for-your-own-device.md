## Requirements

### Know the basics of web-based Bluetooth development
[A Developer’s Guide to Bluetooth Technology](https://www.bluetooth.com/blog/a-developers-guide-to-bluetooth/) is a great article from the Bluetooth SIG that should get you started with the basic concepts of Bluetooth development. The [Web Bluetooth Specification](https://webbluetoothcg.github.io/web-bluetooth/#introduction) and this [article from web.dev](https://web.dev/bluetooth/) provide you with information about Web Bluetooth and its implementation.

### Get familiar with Blu
In order to configure Blu for your device, you should first get familiar with the framework. A good starting point is to check out the [playground](https://maxherrmann.github.io/blu-playground/), as well as the source code of some of the [examples](https://github.com/maxherrmann/blu-playground/tree/main/examples). In order to understand the inner workings of Blu, consult the [API reference](https://github.com/maxherrmann/blu/wiki#blu-api-reference).

### Get familiar with your device
It is necessary that you know your device’s Bluetooth protocol. You need to know the specification for all the services, characteristics and descriptors you wish to implement. An example for an open Bluetooth specification is the [default Bluetooth profile for the BBC micro:bit](https://lancaster-university.github.io/microbit-docs/resources/bluetooth/bluetooth_profile.html). If your device’s protocol is not public, you could try to reverse engineer it. See [useful links](#useful-links) for further reading material.

## Setup

### Clone the Blu Playground
Before doing anything else, you should first clone the [Blu Playground](https://github.com/maxherrmann/blu-playground).

```sh
git clone https://github.com/maxherrmann/blu-playground.git
```

### Duplicate the Starter Kit example
After cloning the playground, duplicate the [Starter Kit example](https://github.com/maxherrmann/blu-playground/tree/main/examples/starter-kit) located in the `/examples/starter-kit` directory and rename it. Choose a name that resembles your device, e.g. `my-device`.

```sh
cd blu-playground
cp -pr examples/starter-kit -T examples/my-device
```

### Configure the example
Open the `/example.js` file within the newly created directory and edit the `name` and `description` properties according to your device. Here’s an example:

```js
// /my-device/example.js

export default {
	name: "My Device",
	description: "Implementation example for my device."
}
```

### Expose your example
In order to make the example available in the playground, you have to expose it. Open the `/examples/examples.js` file and replace the existing array entries with the name of your example directory that you chose earlier. Here’s an example:

```js
// /examples/examples.js

export default [
	"my-device"
]
```

### Open the playground
Serve the playground on a local HTTP server and open it. If you use Visual Studio Code, I recommend getting the [Live Server extension](https://github.com/ritwickdey/vscode-live-server) for this. Your newly created example should now be loaded automatically. It should be selected in the drop-down located in the sidebar:

<img src="https://max-herrmann.com/deploy/blu/blu-wiki_playground-example-selection.png?0" width="300" alt="Example selection drop-down in the playground">

> Note: You can of course set up your Blu configuration without using the playground if you feel comfortable to implement it into your own environment right away.

## Configuration

For this guide, let’s assume that our device’s physical interface contains a single button that can be pressed. Our device’s Bluetooth protocol features a “Button Service” that contains a single “Button State Characteristic” which indicates wether the button is pressed or not.

### Create the service descriptions
Open the `/config/serviceDescriptions.js` file from your example’s directory and add the description for the Button Service to the exported array. Here’s an example:

```js
// /my-device/config/serviceDescriptions.js

const {
	ServiceDescription,
	Service,
	CharacteristicDescription,
	Characteristic
} = blu

export default [
	// Services that our device implements …
	new ServiceDescription(
		"Button Service", // Service name
		"buttonService", // Service identifier
		Service, // Service class (generic `Service` for now)
		"e95d9882-251d-470a-a062-fa1922dfa9a8", // Service UUID
		[
			new CharacteristicDescription(
				"Button State Characteristic", // Characteristic name
				"buttonStateCharacteristic", // Characteristic identifier
				Characteristic, // Characteristic class (generic `Characteristic` for now)
				"e95dda90-251d-470a-a062-fa1922dfa9a8", // Characteristic UUID
				[
					// Descriptors that this characteristic implements …
				],
				"R--N" // Characteristic properties
			)
		]
	)
]
```

### Create the scanner configuration
Open the `/config/scannerConfig.js` file from your example’s directory and alter the exported object. For a list of available configuration options, see the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/Bluetooth/requestDevice#parameters). Here’s an example:

```js
// /my-device/config/scannerConfig.js

import serviceDescriptions from "./serviceDescriptions.js"

export default {
	filters: [
		{ name: "My Device" } // Only scan for devices with the name "My Device"
	],
	optionalServices: // Discover these services once the device is connected
		serviceDescriptions
		.map(serviceDescription => serviceDescription.uuid)
}
```

> Note: If you do not include your device’s service UUIDs in the scanner configuration, they won’t be discoverable when connecting your device.

### Implement the device’s services and characteristics
Open the `/config/services` directory. This directory will contain the implementation for our device’s services. We will start with the Button Service.

To get going, create a directory named `button` that holds a `buttonService.js` file. The file should `default export` a class that extends [`Service`](Service). It should look like this:

```js
// /my-device/config/services/button/buttonService.js

const { Service } = blu

export default class ButtonService extends Service {}
```

The service does not contain any logic and merely acts as a wrapper for its characteristics. So let’s take care of the Button State Characteristic. Create a directory named `characteristics` within the previously created `button` directory. This directory will contain the implementation for the service’s characteristics. Now create a `buttonStateCharacteristic.js` file that `default export`’s a class that extends [`Characteristic`](Characteristic). Here’s how it should look for now:

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic } = blu

export default class ButtonStateCharacteristic extends Characteristic {}
```

Next we will fill the characteristic with logic. First we will need a getter for the button’s state. I recommend working with a private property `#buttonState` here, as it should not be modifiable from the outside …

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic } = blu

export default class ButtonStateCharacteristic extends Characteristic {
	#buttonState = null

	get buttonState() {
		return this.#buttonState
	}
}
```

Now that we have a getter for the button’s state, we need to update its value based on notifications from the device. For this we need to communicate with the device. This is where [`Request`](Request)s and [`Response`](Response)s come in to play.

As we described earlier, the Button State Characteristic has the following properties: Read and Notify (`R--N`). This means that you can read from the characteristic and have it send notifications. In this case, you can read the button’s state and get notified when the button’s state changes.

As notifications can also be seen as responses from the characteristic, we create a class that extends [`Response`](Response) in the same file. The response holds a single getter called `buttonState`…

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic, Response } = blu

// …

class ButtonStateResponse extends Response {
	get buttonState() {
		return this.data.getUint8(0) // Read the button state from the response’s data
	}
}
```

Now we instruct our characteristic to treat all incoming responses (including notifications) as `ButtonStateResponse`s:

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic, Response } = blu

export default class ButtonStateCharacteristic extends Characteristic {
	responseType = ButtonStateResponse

	#buttonState = null

	get buttonState() {
		return this.#buttonState
	}
}

// …
```

The last thing we need to do to finish our implementation of the Button State Characteristic, is to react to the notifications it sends. For this task we can utilize the `onceReady` hook. `onceReady` is an overridable asynchronous function of [`Characteristic`](Characteristic) that is executed once the characteristic is ready to use.

We first need to read the initial button state from the device though. We can use `buttonState` as our `responseProperty` in the `read` call, as we implemented it in our `ButtonStateResponse` class earlier …

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic, Response } = blu

export default class ButtonStateCharacteristic extends Characteristic {
	responseType = ButtonStateResponse

	#buttonState = null

	async onceReady() {
		// Read initial button state.
		this.#buttonState = await this.read("buttonState")
	}

	get buttonState() {
		return this.#buttonState
	}
}

// …
```

Then, we add an event listener for the `Characteristic`’s `notification` event that updates our internal `#buttonState` property …

```js
// /my-device/config/services/button/characteristics/buttonStateCharacteristic.js

const { Characteristic, Response } = blu

export default class ButtonStateCharacteristic extends Characteristic {
	responseType = ButtonStateResponse

	#buttonState = null

	async onceReady() {
		// Read initial button state.
		this.#buttonState = await this.read("buttonState")

		this.on("notification", response => {
			// Update button state based on notifications.
			this.#buttonState = response.buttonState

			// Emit `button-state-changed` events.
			this.service.device.emit("button-state-changed", this.buttonState)
        })
	}

	get buttonState() {
		return this.#buttonState
	}
}

// …
```

One thing you might be wondering about: Why do we emit the `button-state-changed` event from `this.service.device` and not from `this`, i.e. the `ButtonStateCharacteristic`, itself? The answer is: We are providing a better interface for our clients with this.

Here’s what a client registering an event listener for our `button-state-changed` event would look like if we emitted it from `this`:

```js
device.buttonService.buttonStateCharacteristic.on("button-state-changed", () => {
	// …
})
```

And here’s the same thing with us emitting the event from `this.service.device`:

```js
device.on("button-state-changed", () => {
	// …
})
```

Our solution has the benefit that it does not require our client to be aware of which services and characteristics our device implements. They can just work with the `device` itself.

Now, another thing that might seem odd at first, is the fact that we do not provide a function, e.g. `readButtonState()`, to our clients that reads the button state from the characteristic. This is due to the fact that we try to make as few Bluetooth GATT operations as possible. Since we always know the button state because of the notifications the characteristic sends, we can keep track of it and provide our clients with a `buttonState` getter that returns this cached value. This way we do not need to perform a `read` operation every time the client wants to get the button state.

One last thing we need to do is to include our newly created services and characteristics in the `serviceDescriptions.js` file we modified earlier …

```js
// /my-device/config/serviceDescriptions.js

const {
	ServiceDescription,
	CharacteristicDescription
} = blu

// Import all custom services and characteristics …
import ButtonService from "./services/button/buttonService.js"
import ButtonStateCharacteristic from "./services/button/characteristics/buttonStateCharacteristic.js"

export default [
	new ServiceDescription(
		"Button Service",
		"buttonService",
		ButtonService, // Use `ButtonService` instead of `Service`
		"e95d9882-251d-470a-a062-fa1922dfa9a8",
		[
			new CharacteristicDescription(
				"Button State Characteristic",
				"buttonStateCharacteristic",
				ButtonStateCharacteristic, // Use `ButtonStateCharacteristic` instead of `Characteristic`
				"e95dda90-251d-470a-a062-fa1922dfa9a8",
				[],
				"R--N"
			)
		]
	)
]
```

We have now successfully implemented all of our services and characteristics and can move on to the device itself.

### Implement the device’s interface
Open the `/config/device.js` file from your example’s directory and alter the existing class to represent the functionality of our device. Here’s an example:

```js
const { Device } = blu

import serviceDescriptions from "./serviceDescriptions.js"

export default class MyDevice extends Device {
	serviceDescriptions = serviceDescriptions

	constructor(bluetoothDevice) {
		super(bluetoothDevice)

		this.addChannel("button-state-changed")
	}

	get buttonState() {
		return this.buttonService.buttonStateCharacteristic.buttonState
	}
}
```

> Note: You can of course choose not to implement a custom device class and only control your device through its services. In this case, `export default Device` does the trick. However, as we discussed earlier, this is not ideal when it comes to client interaction.

What did we exactly change?

We added an event channel called `button-state-changed` to our device, because we need it to relay our button state change events from the `ButtonStateCharacteristic`. Manual channel addition is required here, as [`Device`](Device) is an [`EventEmitter`](EventEmitter) in strict mode. That is to prevent outside interference with our device interface.

We also added a getter called `buttonState` that relays the current button state from the `ButtonStateCharacteristic` characteristic.

And that’s it! We successfully implemented our device interface. Now let’s test what we have written.

## Testing

Open the playground, reload it if necessary and connect your device. Once the device has been connected, its interface will be available as a global variable named `device`.

## Useful links

### Bluetooth specification
- [List of assigned numbers, e.g. GATT UUIDs (Bluetooth SIG)](https://www.bluetooth.com/specifications/assigned-numbers/)
- [List of public Bluetooth specifications (Bluetooth SIG)](https://www.bluetooth.com/specifications/specs/)

### Reverse engineering of Bluetooth protocols
- [Bluetooth Reverse Engineering: Tools and Techniques (YouTube)](https://www.youtube.com/watch?v=gCQ3iSy6R-U)
- [Reverse Engineering a Bluetooth Lightbulb (Medium)](https://urish.medium.com/reverse-engineering-a-bluetooth-lightbulb-56580fcb7546)