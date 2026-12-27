# ShengHidInput

XNU `IOHIDDevice` input driver for `sheng` touch and physical buttons.

- When enabled, the BLE pen observer selects report formats by Bluetooth vendor and product IDs. The included M80p and P81c profiles use Report 5 for pressure and Report 2 for buttons.
- Exposes multitouch panels and a dedicated Consumer Control (`0x0C/0x01`) service for instant single-press power and volume lock/wake.

Build and interface details: [documentation](https://unixnu.com/drivers/sheng-hid-input). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
