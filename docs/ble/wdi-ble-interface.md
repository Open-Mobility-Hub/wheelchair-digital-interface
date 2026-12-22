# Bluetooth Wheelchair Digital Interface
HIDs connected over Bluetooth have the same mapping and features as [USB](../usb/wdi-usb-interface.md).

This applies to both Bluetooth transports:
* **Bluetooth Classic (BR/EDR)** devices using the Bluetooth HID Profile.
* **Bluetooth Low Energy (BLE)** devices using HID over GATT (HOGP).

Which transport(s) a host supports, and the method(s) for pairing and connecting HIDs to it, are left to the implementer. See the [host-side implementations](../implementations/implementations.md) for what each host supports.

The [Wheelchair HID](../wheelchair/wheelchair-hid.md) is separate from this mapping and is defined for Bluetooth LE (and USB) only.
