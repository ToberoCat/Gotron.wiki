# Device class
***

When you want to access an android device, you'll have to create a connection between your computer and the device. This can be done with the device class provided by gotron.
The device class is located at `src/device/Device.ts` and contains some controllers, which we'll cover later on.
To create a device, it isn't recommended to directly create a new instance of it with the device's serial id. You should use one of the classes gotron provides.

### platformVersion(): Promise<string>
Gives you the platform version of this device. The platform version is a string.

#### Example
```typescript
const platform = await device.platformVersion();
```

### async adb(command: string): Promise<ExecResult>
Run a command as this device. The command parameter can be any adb command. The execution will look like this: `adb -s <deviceId> <command>`
Returns a `ExecResult`, which contains the stdout and stderr.

#### Example
```typescript
const { stdout, stderr }= await device.adb("devices");
```

# Devices

## Emulator
***

The Emulator extends the device and has static methods to start a new emulator or connect to an already existing one.

### static async connectToEmulator(port: number): Promise<Emulator>
This method creates a connection between your computer and an already running emulator. The port is the number the emulator listens to. Usually defaults to 5555 when you haven't specificed it.
It returns a promise with the emulator.

#### Example
```typescript
import { Emulator } from "gotron/lib/device/Emulator";

(async () => {
  const device = await Emulator.connectToEmulator(5555);
  // ... Use the device
})();
```

### static async newEmulator(port: number, emulatorId?: string): Promise<Emulator>
This method creates a new emulator listening at the given port. A new emulator will be started this time, where the avd is going to be the emulatorId.
It also returns a promise with the created emulator automatically connected.

#### Example
```typescript
import { Emulator } from "gotron/lib/device/Emulator";

(async () => {
  const device = await Emulator.newEmulator(5555, "AVD NAME HERE");
  // ... Use the device
})();
```

### static async getInstalledDevices(): Promise<string[]>
This method lists all available avd names you can start using the `newEmulator(port: number, emulatorId?: string): Promise<Emulator>` method
It returns a promise containing a array of all available avds.

#### Example
```typescript
import { Emulator } from "gotron/lib/device/Emulator";

(async () => {
  const avd = (await Emulator.getInstalledDevices())[0];
  const device = await Emulator.newEmulator(5555, avd);
  // ... Use the device
})();
```

## USBDevice
***

A USB Device is connected to your computer using a cable. The device has to have usb debugging enabled for this connection to work.

### static connectToDevice(serialId: string): USBDevice

Connects to a device with the serialId. Returns a USBDevice instance.

#### Example
```typescript
import { USBDevice } from "./lib/device/USBDevice";

(async () => {
  const device = await USBDevice.connectToDevice("RJSGEH9865");
  // ... Use the device
})();
```
