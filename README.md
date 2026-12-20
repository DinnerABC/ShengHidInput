# ShengHidInput

XNU `IOHIDDevice` input driver for `sheng` touch and physical buttons.

- Exposes multitouch panels and a dedicated Consumer Control (`0x0C/0x01`) service for instant single-press power and volume lock/wake.

Build and interface details: [documentation](https://unixnu.com/drivers/sheng-hid-input). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).

## Personal Focus Pen support

The macOS digitizer and pointer use separate HID services alongside split finger input. Pen motion and BLE pressure support are built with the companion DinnerABC device branch.
