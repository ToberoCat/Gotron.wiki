# Gotron API
## Devices
When you want to access an android device, you'll have to create a connection between your computer and the device. This can be done with the device class provided by gotron.
The device class is located at `src/device/Device.ts` and contains some controllers, which we'll cover later on.
To create a device, it isn't recommended to directly create a new instance of it with the device's serial id. You should use one of the classes gotron provides.

### Emulator
***

The Emulator extends the device and has static methods to start a new emulator or connect to an already existing one.

#### connectToEmulator(port: number): Promise<Emulator>
This method creates a connection between your computer and an already running emulator. The port is the number the emulator listens to. Usually defaults to 5555 when you haven't specificed it.
It returns a promise with the emulator.

##### Example
```typescript
import { Emulator } from "./lib/device/Emulator";

(async () => {
  const device = await Emulator.connectToEmulator(5555);
  // ... Use the device
})();
```

#### newEmulator(port: number, emulatorId?: string): Promise<Emulator>
This metod creates a new emulator listening at the given port.