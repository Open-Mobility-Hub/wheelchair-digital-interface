# Wheelchair HID — LUCI Vendor Extensions

## Version
- Version 0.2
- December 21, 2026

## Scope

**LUCI's initial Wheelchair HID implementation is in development will be released in LuciCore 4.0. All information in this document should be considered pre-release.**

This document defines LUCI's bit assignments within the `WDI Vendor Specific1` fields of the Wheelchair HID specification, and describes the limitations of LUCI's initial implementation. It is a vendor-specific extension to the [Wheelchair HID specification ](../wheelchair-hid.md).

A Wheelchair host WDI implementation produced by LUCI Mobility, Inc. identifies itself via the assigned manufacturer ID `0x000B` at bytes 0–1 of the Host UUID in the Keepalive Response report (see Wheelchair HID Appendix F: Manufacturer IDs for the authoritative registry).

The `WDI Vendor Specific1` and `WDI Vendor Specific2` fields form a per-manufacturer namespace. Bit 0 of Control's Vendor Specific fields is the Modifier bit; the Modifier convention itself is shared at the spec level, but LUCI — like any manufacturer — may pair the Modifier with its own bit assignments to define alternate functions, following the `0+X` notation used in Standard1, and LUCI defines what those pairings mean. All other Vendor Specific bits (including all 32 bits of Feedback's Vendor Specific fields) are LUCI's to define here. Bits not listed below are unused by LUCI today. Other manufacturers have the same full independent access to their own per-manufacturer namespace and may use the same bit numbers (and Modifier pairings) for entirely different functions; the manufacturer ID at bytes 0–1 of the Host UUID disambiguates which manufacturer's vendor document an App or Device should apply.

## Control Report — WDI Vendor Specific1 Bits

LUCI uses the following bits in the Control report's `WDI Vendor Specific1` `UInt32` field (sent from App or Device to the Wheelchair host).

| Bit | Function Name |
|-----|---------------|
| 1 | LUCI Override |
| 2 | REACT toggle |

LUCI defines no Modifier (`0+X`) combinations for these bits.

## Feedback Report — WDI Vendor Specific1 Bits

LUCI uses the following bits in the Feedback report's `WDI Vendor Specific1` `UInt32` field (sent from the Wheelchair host to the App or Device).

| Bit | Function Name |
|-----|---------------|
| 0 | LUCI Override is off |
| 1 | LUCI Override is on |
| 2 | REACT is off |
| 3 | REACT is on |

## Initial Implementation Limitations

These apply to LUCI's initial Wheelchair HID implementation and may change in later releases.

### Connection
1. Only USB is supported. Wheelchair HID over Bluetooth is not yet supported.
1. Drive Enable is ignored until the device has sent its first Keepalive report.
1. The Host UUID is generated once per LUCI unit and kept across LuciCore software updates.

### Control Report
1. Menu and Horn have no action, because LUCI has no chair function for them.
1. `WDI Standard2` and `WDI Vendor Specific2` are ignored.
1. Cycle Profile behaves the same as Profile Up (next profile).
1. If more than one seating bit is set at once, only one function moves, in this priority order: Tilt, Recline, Legs, Elevate, Footplates, Stand, then Memory 1–6 and Memory Home. The Modifier bit reverses seating direction but does not affect memory positions.

### Feedback Report
1. Feedback is sent when the device sends a Request Feedback report, and whenever drive enabled, mode, speed setting, profile or LUCI Override state changes (at most every 100 ms).
1. The following are always sent as 0 (unknown):
    * Blinker, headlight and hazard states (`WDI Standard` bits 4–11).
    * REACT state (`WDI Vendor Specific1` bits 2–3).
1. Mode is reported only as Drive or Seating; any mode other than drive is reported as Seating.
1. Movement restriction is reported as No Movement in any mode other than drive, or while the Wheelchair HID Stop function (or another LUCI WDI input) is holding an emergency stop, and No Movement Restriction otherwise. Limited Speed (`WDI Standard` bit 13) is never sent, and emergency stops from other sources are not reflected.

### Known Issues
1. If a Wheelchair HID device and a gamepad are connected at the same time, the Wheelchair HID Modifier bit also reverses seating direction for the gamepad, and the gamepad's seating-down button also reverses it for the Wheelchair HID device.
1. If Shift is held on a connected keyboard, Profile Down from a Wheelchair HID device also toggles the left blinker.

## Version History
- 0.2 Assigned Control `WDI Vendor Specific1` bit 2 to REACT toggle and Feedback `WDI Vendor Specific1` bits 2–3 to REACT state (previously "Future LUCI feature"). Added limitations of LUCI's initial Wheelchair HID implementation.
- 0.1 Initial version. Extracted LUCI bit assignments from the [Wheelchair HID specification ](../wheelchair-hid.md) (formerly listed in the `WDI Vendor Specific1` tables of the Wheelchair Control HID and Wheelchair Feedback HID descriptors in Wheelchair HID 3.1 and earlier).
