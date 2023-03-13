# DefaultApp
***

The default app enum contains the some packages that are installed by default.
The enum currently holds:
- `CHROME`
- `CAMERA`

# AppElement

### constructor(device: Device, rawElement)
Creates a new app element. Reads the rawElement attributes to create the element.

### click(): Promise<ExecResult>
Clicks this element. Doesn't autoscroll to the make the element visible right now

#### Example
```typescript
  const hierarchy = await emulator.hierarchy();
  const element = hierarchy.findElementsByText("Chrome")[0];
  await element.click();
```

### async type(text: string): Promise<ExecResult>
Types the given text into the element. The element gets clicked before typing automatically. No other buttons except the ones required to create the text will be pressed in the process (No enter / closing of the keyboard)

#### Example
```typescript
  const hierarchy = await emulator.hierarchy();
  const searchField = hierarchy.findElementsByText("Search or type", true)[0];
  await searchField.type("https://www.npmjs.com/package/gotron");
```

###  get rawElement(): SelectedValue
Gets the raw element
