# Wheelchair HID

## Version
- Version 3.4
- December 22, 2026

## Description
- The Wheelchair HID is intended for bidirectional communication between a Wheelchair host Wheelchair Digital Interface (WDI) implementation and a Bluetooth LE or USB connected App or Device.
- A Wheelchair Control HID Descriptor is defined for an App or Device to send HID reports to the Wheelchair host WDI implementation.
- A Wheelchair Keepalive HID Descriptor is defined for an App or Device to send keepalive reports to the Wheelchair host WDI implementation.
- A Wheelchair Keepalive Response HID Descriptor is defined for the Wheelchair host WDI implementation to send a response to the App or Device upon receiving a Keepalive report.
- A Wheelchair Request Feedback HID Descriptor is defined for an App or Device to request that the Wheelchair host WDI implementation send a Wheelchair Feedback HID report.
- A Wheelchair Feedback HID Descriptor is defined for a Wheelchair host WDI implementation to send Wheelchair Feedback HID reports to an App or Device.

## Keepalive
- A mandatory Keepalive report shall be sent from an App or Device to the Wheelchair host WDI implementation. Apps and Devices must begin sending Keepalive reports after a stable connection is established. The App or Device shall send a Keepalive report every ~233ms. Sending a control report or request feedback report resets the keepalive timer. If a control report or request feedback report has been sent since the last keepalive timer reset, no keepalive report is required until 233ms after the most recent sent report (keepalive, control, or request feedback). Control reports and request feedback reports are not constrained by the 233ms keepalive interval. Control reports may be sent at any rate, subject to release report timing requirements (see Sending Release Reports). Request feedback reports have their own recommended interval (see Request Feedback Timing). This allows the App or Device to avoid transmit congestion by not sending unnecessary keepalive reports when control or request feedback reports are already being sent.
- The Wheelchair host WDI implementation shall handle the Keepalive reports. 
- The Wheelchair host WDI implementation shall check that a keepalive report, control report, or request feedback report is received at least every 257ms.
- The Wheelchair host WDI implementation shall send a Keepalive Response report to the App or Device upon receiving a Keepalive report. The Keepalive Response report contains a unique host UUID (16 bytes). The first two bytes of the host UUID encode a 16-bit manufacturer ID identifying the wheelchair manufacturer (see Appendix F). The App or Device shall use the Keepalive Response report to identify the Wheelchair host WDI implementation, and may extract the manufacturer ID from the host UUID to identify the manufacturer.
- For Bluetooth LE connections, in the case of the first time an app or device is connected to a Wheelchair host WDI implementation, after receiving the first Keepalive Response report the app or device shall save the host ID for subsequent connection checks.
- For subsequent Bluetooth LE connections, after receiving the first Keepalive Response report the app or device shall compare the received host ID against the saved host ID. If the host IDs match proceed as normal. If the host IDs do not match then the app or device shall stop sending all reports (keepalive, control, and request feedback) in order to trigger a Wheelchair host WDI implementation disconnect. After this particular disconnect the app or device shall delay advertising for 15 seconds.
- The app or device shall provide a mechanism to clear a saved host ID.
- The app or device should provide a way for a user to see the host ID. The full 16-byte host UUID should be displayed (e.g., in standard string form); displaying only a partial form (such as a truncated UUID, hash, or the manufacturer name alone) is not sufficient.
- For Bluetooth LE connections, the Wheelchair host WDI implementation shall disconnect the Bluetooth LE connection if three consecutive report timeouts occur (no keepalive, control, or request feedback report received within three consecutive 257ms windows). The Wheelchair host WDI implementation shall treat this as a Release Report and Disable Drive.
- For USB connections, if three consecutive report timeouts occur (no keepalive, control, or request feedback report received within three consecutive 257ms windows), the Wheelchair host WDI implementation shall treat this as a Release Report and Disable Drive.

## Disconnects
- The Wheelchair host WDI implementation shall handle every disconnect from Wheelchair HID.
- For both Bluetooth LE and USB connections, the Wheelchair host WDI implementation shall treat HID disconnects as a Release Report and Disable Drive.

---

## Wheelchair Control HID

### Wheelchair Control HID Descriptor
- x coordinate SInt8  -127 left to 127 right
- y coordinate SInt8  -127 forward to 127 reverse
- WDI Standard1 UInt32  Bit flags
- WDI Standard2 UInt32  Bit flags
- WDI Vendor Specific1 UInt32  Bit flags
- WDI Vendor Specific2 UInt32  Bit flags
- Bit 31 of each UInt32 field is not usable and shall be 0 (see Appendix A).

### Wheelchair Control HID Release Report
- x = 0
- y = 0
- Standard1 = 0
- Standard2 = 0
- Vendor1 = 0
- Vendor2 = 0

### WDI Standard1 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Modifier |
| 1 | Stop |
| 2 | Drive Enable |
| 3 | Cycle Profile |
| 4 | Hazards |
| 5 | Cycle Mode |
| 6 | Speed Down |
| 7 | Speed Up |
| 8 | Left Blinker |
| 9 | Right Blinker |
| 10 | Menu |
| 11 | Profile Up |
| 12 | Drive Disable |
| 13 | Headlights |
| 14 | Horn |
| 15 | Profile Down |
| 16 | Memory 1 |
| 17 | Memory 2 |
| 18 | Memory 3 |
| 19 | Memory 4 |
| 20 | Memory 5 |
| 21 | Memory 6 |
| 22 | Memory Home |
| 23 | Reserved for future use |
| 24 | Tilt Forward |
| 0+24 | Tilt Backward |
| 25 | Recline Forward |
| 0+25 | Recline Backward |
| 26 | Legs Up |
| 0+26 | Legs Down |
| 27 | Elevate Up |
| 0+27 | Elevate Down |
| 28 | Footplates Up |
| 0+28 | Footplates Down |
| 29 | Stand Up |
| 0+29 | Stand Down |
| 30 | Seat Reserved for future use1 Up |
| 0+30 | Seat Reserved for future use1 Down |
| 31 | Not usable. Shall be 0. |


### WDI Standard2 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Modifier |
| 1 | Seat Reserved for future use2 Up |
| 0+1 | Seat Reserved for future use2 Down |
| 2 | Reserved for future use |
| 3 | Reserved for future use |
| 4 | Reserved for future use |
| 5 | Reserved for future use |
| 6 | Reserved for future use |
| 7 | Reserved for future use |
| 8 | Reserved for future use |
| 9 | Reserved for future use |
| 10 | Reserved for future use |
| 11 | Reserved for future use |
| 12 | Reserved for future use |
| 13 | Reserved for future use |
| 14 | Reserved for future use |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |


### WDI Vendor Specific Bit Interpretation
The `WDI Vendor Specific1` and `WDI Vendor Specific2` fields form a per-manufacturer namespace. Bit 0 is the Modifier bit; the Modifier convention itself ("modifier active") is shared at the spec level, but each manufacturer may pair the Modifier with its own bit assignments to define alternate functions, following the `0+X` notation used in Standard1. Each manufacturer defines bits 1–30 of these fields, and any Modifier-paired interpretations of them, independently — the same bit number, and the same Modifier-paired combination, may carry entirely different meanings for different manufacturers. This specification lists bits 1–30 as "Reserved for future use" because the main spec is manufacturer-agnostic; the actual definitions live in each manufacturer's own vendor document. Bit 31 is not usable and shall be 0 (see Appendix A).

The 16-bit manufacturer ID at bytes 0–1 of the Host UUID in the Keepalive Response report (see Appendix F: Manufacturer IDs) identifies which manufacturer's vendor document applies for a given host. Vendor documents are maintained separately (see [Vendors](vendors/vendors.md)). An App or Device shall extract the manufacturer ID and apply that manufacturer's vendor document when interpreting (or generating) `WDI Vendor Specific1` and `WDI Vendor Specific2` for that host.

### WDI Vendor Specific1 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Modifier |
| 1 | Reserved for future use |
| 2 | Reserved for future use |
| 3 | Reserved for future use |
| 4 | Reserved for future use |
| 5 | Reserved for future use |
| 6 | Reserved for future use |
| 7 | Reserved for future use |
| 8 | Reserved for future use |
| 9 | Reserved for future use |
| 10 | Reserved for future use |
| 11 | Reserved for future use |
| 12 | Reserved for future use |
| 13 | Reserved for future use |
| 14 | Reserved for future use |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |


### WDI Vendor Specific2 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Modifier |
| 1 | Reserved for future use |
| 2 | Reserved for future use |
| 3 | Reserved for future use |
| 4 | Reserved for future use |
| 5 | Reserved for future use |
| 6 | Reserved for future use |
| 7 | Reserved for future use |
| 8 | Reserved for future use |
| 9 | Reserved for future use |
| 10 | Reserved for future use |
| 11 | Reserved for future use |
| 12 | Reserved for future use |
| 13 | Reserved for future use |
| 14 | Reserved for future use |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |

---

## Wheelchair Request Feedback HID

### Description
- The Wheelchair Request Feedback HID report is sent from an App or Device to request that the Wheelchair host WDI implementation send a full Wheelchair Feedback HID report in response.
- Sending this report is the only mechanism for an App or Device to request feedback.

### Request Feedback Timing
- For periodic request/response scenarios, a greater than 0.750 second (>750 milliseconds) interval is recommended.

### Wheelchair Request Feedback HID Descriptor
- Request UInt8  (shall be set to 0x01)

### Wheelchair Request Feedback HID Report
- Request = 0x01

---

## Wheelchair Keepalive HID

### Description
- The Wheelchair Keepalive HID report is sent from an App or Device to indicate to the Wheelchair host WDI implementation that the connection is active.
- Sending this report is mandatory.
- Keepalives shall be used over both Bluetooth LE and USB connections.

### Wheelchair Keepalive HID Descriptor
- Keepalive UInt8  (shall be set to 0x01)

### Wheelchair Keepalive HID Report
- Keepalive = 0x01

---

## Wheelchair Keepalive Response HID

### Description
- The Wheelchair Keepalive Response HID report is sent from the Wheelchair host WDI implementation to the App or Device in response to receiving a Keepalive report.
- Sending this report is mandatory upon receiving a Keepalive report.
- The report contains a unique host UUID that identifies the Wheelchair host.
- The first two bytes of the host UUID encode a 16-bit manufacturer ID that identifies the wheelchair manufacturer (see Appendix F).
- The App or Device shall use the Keepalive Response report to identify the Wheelchair host WDI implementation.
- The App or Device may extract the manufacturer ID from the first two bytes of the host UUID to identify the wheelchair manufacturer.

### Wheelchair Keepalive Response HID Descriptor
- Host UUID UInt8[16]  (128-bit UUID, 16 bytes, transmitted in big-endian / network byte order)

### Wheelchair Keepalive Response HID Report
- Host UUID = 16-byte unique identifier
  - Bytes 0–1: 16-bit manufacturer ID, big-endian (see Appendix F)
  - Bytes 2–15: cryptographically random or derived from a unique hardware identifier of the host, with RFC 4122 version 4 and variant markers preserved (see Host UUID Requirements)

### Host UUID Requirements
- The Host UUID shall have the form of an RFC 4122 version 4 UUID (see the two markers below).
- The Host UUID shall be unique to the Wheelchair host WDI implementation.
- The Host UUID shall remain constant for the lifetime of the Wheelchair host WDI implementation.
- The 16 bytes shall be transmitted in big-endian / network byte order. Byte 0 of the report corresponds to the leftmost hex pair of the UUID in standard string form (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`).
- Bytes 0–1 shall contain the 16-bit manufacturer ID in big-endian order (see Appendix F for assigned values).
- Bytes 2–15 shall be cryptographically random or derived from a unique hardware identifier of the host, so that they are unique across hosts from the same manufacturer.
- The high nibble of byte 6 shall be `0x4` (UUID version 4 marker).
- The top two bits of byte 8 shall be `0b10` (RFC 4122 variant marker).
- A manufacturer that has not been assigned an ID shall use `0x0000` (unknown / unassigned, see Appendix F).

### Manufacturer ID Extraction
- Apps and Devices may parse bytes 0–1 of the host UUID as a big-endian 16-bit unsigned integer to obtain the manufacturer ID.
- Apps and Devices may use the manufacturer ID to display the manufacturer name, filter or categorize known hosts, or apply manufacturer-specific behavior.
- The full 16-byte host UUID, not the manufacturer ID alone, shall continue to be used for host identity (save / compare) per the Keepalive section.

---

## Wheelchair Feedback HID

### Wheelchair Feedback Frequency
- The Wheelchair host WDI implementation should decide when it is appropriate to send Wheelchair Feedback HID reports.
- A Wheelchair Request Feedback HID report is defined for a request/response scenario where the App or Device can send a Request Feedback HID report and the Wheelchair host WDI implementation should send a full Wheelchair Feedback HID report in response.
- The Wheelchair host WDI implementation shall always send a full Wheelchair Feedback HID report containing all fields. If any values are unknown or unavailable the corresponding bits or bytes shall be set to 0.
- If an App or Device has been receiving Wheelchair Feedback HID reports and the reports stop arriving, the App or Device should treat the previously received feedback data as stale and should not rely on it for decision-making or display purposes.

### Wheelchair Feedback HID Descriptor
- WDI Standard UInt32  Bit flags
- WDI Vendor Specific1 UInt32  Bit flags
- WDI Vendor Specific2 UInt32  Bit flags
- Bit 31 of each UInt32 field is not usable and shall be 0 (see Appendix A).
- Speed/Profile UInt8  Packed nibbles
- Velocity UInt8  Packed nibbles
- Odometer UInt32  Lifetime distance in meters
- Reserved for future use UInt8

### Speed/Profile Byte

| Bits | Field | Description |
|------|-------|-------------|
| 7:4 | Speed | Speed setting; 0 = unknown, 1–15 = valid |
| 3:0 | Profile | Profile index; 0 = unknown, 1–15 = valid |

### Velocity Byte

| Bits | Field | Description |
|------|-------|-------------|
| 7:4 | Whole | Whole m/s (0–15) |
| 3:0 | Fraction | Tenths of m/s (0–9 valid) |

Velocity in m/s = Whole + (Fraction ÷ 10)

Range: 0.0 to 15.9 m/s

Note: Fraction values 10–15 (0xA–0xF) are reserved.

### Odometer

The Odometer is a UInt32 holding the lifetime distance traveled by the wheelchair, in meters. It occupies bytes 14–17 of the Feedback report payload (counting from 0) and is transmitted in little-endian byte order.

| Value | Meaning |
|-------|---------|
| 0 | Unknown or unavailable |
| 1–2,147,483,647 | Lifetime distance in meters |

Range: 1 to 2,147,483,647 meters (about 2.147 million km, or about 1.334 million miles)

- The Odometer is a lifetime distance, not a trip distance.
- Forward and reverse travel shall both add to the Odometer.
- The Odometer counts whole meters. A fraction of a meter shall be rounded down, so a lifetime distance of less than 1 meter is sent as 0.
- If the lifetime distance is greater than 2,147,483,647 meters, the Odometer shall stay at 2,147,483,647 (`0x7FFFFFFF`). It shall not wrap to a lower value.
- Bit 31 of the Odometer is not usable and shall be 0 (see Appendix A), which is why `0x7FFFFFFF` is the largest value.

### WDI Standard Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Drive is Disabled |
| 1 | Drive is Enabled |
| 2 | Mode is Drive |
| 3 | Mode is Seating |
| 4 | Left Blinker is off |
| 5 | Left Blinker is on |
| 6 | Right Blinker is off |
| 7 | Right Blinker is on |
| 8 | Headlights are off |
| 9 | Headlights are on |
| 10 | Hazards are off |
| 11 | Hazards are on |
| 12 | No Movement Restriction |
| 13 | Limited Speed |
| 14 | No Movement |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |


### WDI Vendor Specific Bit Interpretation

The `WDI Vendor Specific1` and `WDI Vendor Specific2` fields of the Feedback report form a per-manufacturer namespace. Bits 0–30 of each field are fully available to every manufacturer independently — the same bit number may carry entirely different meanings for different manufacturers. This specification lists bits 0–30 as "Reserved for future use" because the main spec is manufacturer-agnostic; the actual definitions live in each manufacturer's own vendor document. Bit 31 is not usable and shall be 0 (see Appendix A).

The 16-bit manufacturer ID at bytes 0–1 of the Host UUID in the Keepalive Response report (see Appendix F: Manufacturer IDs) identifies which manufacturer's vendor document applies for a given host. Vendor documents are maintained separately (see [Vendors](vendors/vendors.md)). An App or Device shall extract the manufacturer ID and apply that manufacturer's vendor document when interpreting `WDI Vendor Specific1` and `WDI Vendor Specific2` from that host's Feedback reports.

### WDI Vendor Specific1 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Reserved for future use |
| 1 | Reserved for future use |
| 2 | Reserved for future use |
| 3 | Reserved for future use |
| 4 | Reserved for future use |
| 5 | Reserved for future use |
| 6 | Reserved for future use |
| 7 | Reserved for future use |
| 8 | Reserved for future use |
| 9 | Reserved for future use |
| 10 | Reserved for future use |
| 11 | Reserved for future use |
| 12 | Reserved for future use |
| 13 | Reserved for future use |
| 14 | Reserved for future use |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |


### WDI Vendor Specific2 Bits

| Bit | Function Name |
|-----|---------------|
| 0 | Reserved for future use |
| 1 | Reserved for future use |
| 2 | Reserved for future use |
| 3 | Reserved for future use |
| 4 | Reserved for future use |
| 5 | Reserved for future use |
| 6 | Reserved for future use |
| 7 | Reserved for future use |
| 8 | Reserved for future use |
| 9 | Reserved for future use |
| 10 | Reserved for future use |
| 11 | Reserved for future use |
| 12 | Reserved for future use |
| 13 | Reserved for future use |
| 14 | Reserved for future use |
| 15 | Reserved for future use |
| 16 | Reserved for future use |
| 17 | Reserved for future use |
| 18 | Reserved for future use |
| 19 | Reserved for future use |
| 20 | Reserved for future use |
| 21 | Reserved for future use |
| 22 | Reserved for future use |
| 23 | Reserved for future use |
| 24 | Reserved for future use |
| 25 | Reserved for future use |
| 26 | Reserved for future use |
| 27 | Reserved for future use |
| 28 | Reserved for future use |
| 29 | Reserved for future use |
| 30 | Reserved for future use |
| 31 | Not usable. Shall be 0. |

---

## Appendix A: Wheelchair HID Descriptor

Logical Minimum and Logical Maximum are signed values in this HID descriptor, so `0x7FFFFFFF` is the largest maximum that a 32-bit field can declare. A value with bit 31 set lies outside the declared range, and a HID receiver may ignore or alter an out-of-range value. Bit 31 of every 32-bit field in the Control and Feedback reports is therefore not usable and shall be 0.

```
0x06, 0x00, 0xFF,        // Usage Page (Vendor Defined 0xFF00)
0x09, 0x01,              // Usage (Vendor Usage 0x01 - Wheelchair Control Device)
0xA1, 0x01,              // Collection (Application)

// ========== Report ID 0x01: Wheelchair Control (Input from App/Device) ==========
0x85, 0x01,              //   Report ID (1)
0x09, 0x10,              //   Usage (X Coordinate)
0x09, 0x11,              //   Usage (Y Coordinate)
0x15, 0x81,              //   Logical Minimum (-127)
0x25, 0x7F,              //   Logical Maximum (127)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x02,              //   Report Count (2)
0x81, 0x02,              //   Input (Data, Variable, Absolute)

0x09, 0x20,              //   Usage (WDI Standard1)
0x09, 0x21,              //   Usage (WDI Standard2)
0x09, 0x22,              //   Usage (WDI Vendor Specific1)
0x09, 0x23,              //   Usage (WDI Vendor Specific2)
0x15, 0x00,              //   Logical Minimum (0)
0x27, 0xFF, 0xFF, 0xFF, 0x7F,  //   Logical Maximum (0x7FFFFFFF)
0x75, 0x20,              //   Report Size (32 bits)
0x95, 0x04,              //   Report Count (4)
0x81, 0x02,              //   Input (Data, Variable, Absolute)

// ========== Report ID 0x02: Wheelchair Feedback (Output to App/Device) ==========
0x85, 0x02,              //   Report ID (2)
0x09, 0x30,              //   Usage (WDI Feedback Standard)
0x09, 0x31,              //   Usage (WDI Feedback Vendor Specific1)
0x09, 0x32,              //   Usage (WDI Feedback Vendor Specific2)
0x15, 0x00,              //   Logical Minimum (0)
0x27, 0xFF, 0xFF, 0xFF, 0x7F,  //   Logical Maximum (0x7FFFFFFF)
0x75, 0x20,              //   Report Size (32 bits)
0x95, 0x03,              //   Report Count (3)
0x91, 0x02,              //   Output (Data, Variable, Absolute)

0x09, 0x33,              //   Usage (Speed/Profile)
0x09, 0x34,              //   Usage (Velocity)
0x15, 0x00,              //   Logical Minimum (0)
0x26, 0xFF, 0x00,        //   Logical Maximum (255)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x02,              //   Report Count (2)
0x91, 0x02,              //   Output (Data, Variable, Absolute)

0x09, 0x35,              //   Usage (Odometer)
0x15, 0x00,              //   Logical Minimum (0)
0x27, 0xFF, 0xFF, 0xFF, 0x7F,  //   Logical Maximum (0x7FFFFFFF)
0x75, 0x20,              //   Report Size (32 bits)
0x95, 0x01,              //   Report Count (1)
0x91, 0x02,              //   Output (Data, Variable, Absolute)

0x09, 0x36,              //   Usage (Reserved1)
0x15, 0x00,              //   Logical Minimum (0)
0x26, 0xFF, 0x00,        //   Logical Maximum (255)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x01,              //   Report Count (1)
0x91, 0x02,              //   Output (Data, Variable, Absolute)

// ========== Report ID 0x03: Request Feedback (Input from App/Device) ==========
0x85, 0x03,              //   Report ID (3)
0x09, 0x40,              //   Usage (WDI Request Feedback)
0x15, 0x00,              //   Logical Minimum (0)
0x25, 0xFF,              //   Logical Maximum (255)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x01,              //   Report Count (1)
0x81, 0x02,              //   Input (Data, Variable, Absolute)

// ========== Report ID 0x04: Keepalive (Input from App/Device) ==========
0x85, 0x04,              //   Report ID (4)
0x09, 0x50,              //   Usage (WDI Keepalive)
0x15, 0x00,              //   Logical Minimum (0)
0x25, 0xFF,              //   Logical Maximum (255)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x01,              //   Report Count (1)
0x81, 0x02,              //   Input (Data, Variable, Absolute)

// ========== Report ID 0x05: Keepalive Response (Output to App/Device) ==========
0x85, 0x05,              //   Report ID (5)
0x09, 0x51,              //   Usage (WDI Keepalive Response Host UUID)
0x15, 0x00,              //   Logical Minimum (0)
0x26, 0xFF, 0x00,        //   Logical Maximum (255)
0x75, 0x08,              //   Report Size (8 bits)
0x95, 0x10,              //   Report Count (16)
0x91, 0x02,              //   Output (Data, Variable, Absolute)

0xC0                     // End Collection
```
---

## Appendix B: UUID Scheme

### Why Custom UUIDs

The standard Bluetooth HID Service UUID (0x1812) is restricted on mobile platforms. Applications cannot advertise or fully control GATT services using standard HID UUIDs. Custom UUIDs provide full control over the BLE stack while maintaining standard HID report formats.

### UUID Structure

All custom UUIDs share a cryptographically random base with structured increments:

```
10A5xxxx-C4EA-4B47-AE30-A7D9577FC3F9
    ^^^^
    Incrementing identifier (0001-000A)
```

### UUID Assignments

| Purpose | UUID | Replaces |
|---------|------|----------|
| Wheelchair HID Service | `10A50001-C4EA-4B47-AE30-A7D9577FC3F9` | 0x1812 |
| Report Map | `10A50002-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4B |
| HID Information | `10A50003-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4A |
| HID Control Point | `10A50004-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4C |
| Protocol Mode | `10A50005-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4E |
| Input Report (Control) | `10A50006-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4D |
| Output Report (Feedback) | `10A50007-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4D |
| Input Report (Request Feedback) | `10A50008-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4D |
| Input Report (Keepalive) | `10A50009-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4D |
| Output Report (Keepalive Response) | `10A5000A-C4EA-4B47-AE30-A7D9577FC3F9` | 0x2A4D |

### What Remains Standard

Despite custom UUIDs, the following adhere to Bluetooth HID specifications:

- **HID Descriptor format** - Standard USB HID descriptor in Report Map
- **Report data format** - 18-byte Control, 1-byte Request Feedback, 1-byte Keepalive, 16-byte Keepalive Response, 19-byte Feedback per spec
- **Descriptor UUIDs** - CCCD (0x2902) and Report Reference (0x2908). CoreBluetooth 0x2901 and 0x2904
- **HID Information value** - bcdHID 0x0111, flags per HOGP spec

### Coexistence with Standard HID

Custom UUIDs ensure complete isolation from standard HID handling. Standard BLE HID devices (keyboards, gamepads) using 0x1812 are handled by the operating system, while Wheelchair HID devices are handled exclusively by the custom application. Both can operate simultaneously without conflict.

---

## Appendix C: Scanning and Connection (Central)

### C.0 System Configuration

| Requirement | Level | Description |
|-------------|-------|-------------|
| Enable/Disable Option | **RECOMMENDED** | Wheelchair HID WDI implementations SHOULD provide a configuration option in their system settings to enable and disable BLE Wheelchair HID. |
| Default State | **RECOMMENDED** | If an enable/disable option is provided, BLE Wheelchair HID SHOULD be disabled by default. |
| Automatic Operation | **MANDATORY** | When BLE Wheelchair HID is enabled (or if no enable/disable option exists), the implementation SHALL automatically scan for and connect to apps and devices advertising the Wheelchair HID Service UUID. No additional user action should be required, except where the implementation's security policy calls for it (see C.4). Where that policy calls for it, the implementation MAY decline to connect to an app or device, or MAY disconnect from it. |

**Rationale:** Providing an enable/disable option with a disabled default ensures users consciously choose to allow BLE control of their wheelchair, preventing unintended connections. The automatic scan-and-connect behavior when enabled provides a seamless user experience.

### C.1 Scanning Mode

| Requirement | Level | Description |
|-------------|-------|-------------|
| Active Scanning | **MANDATORY** | The 128-bit service UUID (16 bytes) typically cannot fit in the 31-byte advertising packet alongside other required data. Peripherals commonly place the service UUID in the scan response. Active scanning is required to receive scan response data. |
| Service UUID Filter | **MANDATORY** | Filter for the Wheelchair HID Service UUID (`10A50001-C4EA-4B47-AE30-A7D9577FC3F9`) to avoid connecting to unrelated devices. |

### C.2 Scanning Parameters

| Parameter | Reference Value | Recommended Range | Rationale |
|-----------|-----------------|-------------------|-----------|
| Scan Window | 150ms | ≥150ms | Should be large enough to catch at least one advertisement from slow advertisers. iOS background apps advertise every 1-2 seconds; a 150ms window with 200ms interval (~75% duty) will reliably catch these within a few scan cycles. |
| Scan Interval | 200ms | ≤200ms | Combined with 150ms window, provides ~75% duty cycle during active scanning. Scan Interval must be ≥ Scan Window per the BLE spec. |
| Scan Duration | 5 seconds | 3-10 seconds | Long enough to catch slow advertisers even with 1-2 second advertising intervals. |
| Pause Duration | 3 seconds | 2-5 seconds | Reduces power consumption and RF congestion between scan cycles. |

### C.3 Reconnection

| Requirement | Level | Description |
|-------------|-------|-------------|
| Auto-Restart on Disconnect | **RECOMMENDED** | Resuming the scan after a disconnect is mandatory (see D.7). Resume it immediately after an unexpected disconnect, for quick reconnection. |
| Resume Scanning on Discovery Failure | **MANDATORY** | If service or characteristic discovery fails after connecting, disconnect and resume scanning to find a valid peripheral. |

### C.4 Pairing, Bonding and Encryption

Pairing, bonding and encryption are each manufacturer's choice. This specification neither requires nor forbids them, and a Central that uses none of them is compliant. A Central and a Peripheral whose requirements do not match may be unable to work together, even though each complies with this specification.

| Requirement | Level | Description |
|-------------|-------|-------------|
| Manufacturer's Choice | OPTIONAL | The Central MAY require pairing by any method, bonding, an encrypted link, or any combination of these, before it connects to a Peripheral, stays connected to it, or acts on its Control reports. The Central MAY also require none of them. |
| Initiating and Responding | OPTIONAL | The Central MAY initiate pairing and MAY respond to pairing initiated by the Peripheral. |
| Just Works Pairing | **RECOMMENDED** | The Central SHOULD support Just Works BLE pairing, so that Centrals and Peripherals from different manufacturers share one method that needs no display or keypad. A Central whose security policy calls for a stronger method is not required to accept Just Works. |
| Unmet Requirements | OPTIONAL | If a Peripheral does not meet the Central's security requirements, the Central MAY decline to connect to it, MAY decline to act on its Control reports, or MAY disconnect. Such a disconnect is handled like any other disconnect (see D.7). |
| Document Requirements | **MANDATORY** | A manufacturer whose Central requires pairing, bonding or encryption SHALL state those requirements in its vendor document (see WDI Vendor Specific Bit Interpretation), so that makers of Apps and Devices know what the Central expects. |
| Pairing and Keepalive Timing | **INFORMATIONAL** | The keepalive timeout (see D.6) keeps running during pairing. Pairing that completes before the first Keepalive report falls within the grace period. If pairing takes place after the first Keepalive report, the Peripheral has to keep sending reports while pairing completes, or the Central will disconnect after 3 consecutive report timeouts. |

---

## Appendix D: Bluetooth LE Protocol Details (Central)

### D.1 Service and Characteristic Discovery

| Requirement | Level | Description |
|-------------|-------|-------------|
| Discover Wheelchair HID Service | **MANDATORY** | Discover service UUID `10A50001-C4EA-4B47-AE30-A7D9577FC3F9`. If not found, disconnect and resume scanning. |
| Discover Input Report Characteristic | **MANDATORY** | Discover characteristic UUID `10A50006-C4EA-4B47-AE30-A7D9577FC3F9`. This is required for receiving Control reports. If not found, disconnect and resume scanning. |
| Discover Output Report Characteristic | **RECOMMENDED** | Discover characteristic UUID `10A50007-C4EA-4B47-AE30-A7D9577FC3F9`. This is optional; some simple peripherals may not implement feedback. If not found, continue without feedback capability. |
| Discover Request Feedback Characteristic | **RECOMMENDED** | Discover characteristic UUID `10A50008-C4EA-4B47-AE30-A7D9577FC3F9`. This is optional; some simple peripherals may not implement request feedback. If not found, continue without request feedback capability. |
| Discover Keepalive Characteristic | **MANDATORY** | Discover characteristic UUID `10A50009-C4EA-4B47-AE30-A7D9577FC3F9`. This is required for receiving Keepalive reports. If not found, disconnect and resume scanning. |
| Discover Keepalive Response Characteristic | **MANDATORY** | Discover characteristic UUID `10A5000A-C4EA-4B47-AE30-A7D9577FC3F9`. This is required for sending Keepalive Response reports. If not found, disconnect and resume scanning. |
| Enable Notifications on Input Report | **MANDATORY** | If this fails, disconnect and resume scanning, except as Security Before Notifications below allows. |
| Enable Notifications on Request Feedback | **RECOMMENDED** | If the Request Feedback characteristic is discovered, enable notifications to receive feedback requests. If this fails, continue without request feedback capability. |
| Enable Notifications on Keepalive | **MANDATORY** | Enable notifications on the Keepalive characteristic to receive keepalive reports. If this fails, disconnect and resume scanning, except as Security Before Notifications below allows. |
| Security Before Notifications | OPTIONAL | A Peripheral MAY require pairing, bonding or encryption before it accepts a notification enable (see E.6). When enabling notifications fails for that reason, the Central MAY establish the required security and enable notifications again, in place of disconnecting. The Central MAY also wait to enable notifications on a characteristic until its own security requirements are met (see C.4), and MAY enable notifications in any order. |

### D.2 Characteristic Properties

| Characteristic | UUID | Required Properties |
|----------------|------|---------------------|
| Input Report (Control) | `10A50006-...` | Read, Notify |
| Output Report (Feedback) | `10A50007-...` | Write Without Response; Read optional |
| Input Report (Request Feedback) | `10A50008-...` | Read, Notify |
| Input Report (Keepalive) | `10A50009-...` | Read, Notify |
| Output Report (Keepalive Response) | `10A5000A-...` | Write Without Response; Read optional |

### D.3 Data Transfer

| Requirement | Level | Description |
|-------------|-------|-------------|
| Receive Notifications | **MANDATORY** | Control reports (18 bytes) arrive as notifications on the Input Report characteristic. Receiving a Control report resets the keepalive timeout timer. |
| Receive Request Feedback Notifications | **RECOMMENDED** | Request Feedback reports (1 byte) arrive as notifications on the Request Feedback characteristic. Upon receipt, the Central should send a full Wheelchair Feedback HID report. Receiving a Request Feedback report resets the keepalive timeout timer. |
| Receive Keepalive Notifications | **MANDATORY** | Keepalive reports (1 byte) arrive as notifications on the Keepalive characteristic. Upon receipt, the Central shall reset its keepalive timeout timer and send a Keepalive Response report. |
| Send Keepalive Response | **MANDATORY** | Upon receiving a Keepalive report, send a Keepalive Response report (16 bytes) containing the host UUID using Write Without Response on the Keepalive Response characteristic. |
| Write Without Response | **MANDATORY** | Send Feedback reports (19 bytes) using Write Without Response for lowest latency. Do not use Write With Response. |
| Validate Report Size | **RECOMMENDED** | Discard Control reports that are not exactly 18 bytes. Discard Request Feedback reports that are not exactly 1 byte. Discard Keepalive reports that are not exactly 1 byte. |

### D.4 Connection Parameters

| Requirement | Level | Description |
|-------------|-------|-------------|
| Do Not Request Parameters | **RECOMMENDED** | The Central SHOULD NOT request specific connection parameters. Mobile peripherals (iOS, Android) manage connection parameters and will request their preferred values. Conflicting requests can cause connection instability. |
| Accept Parameter Updates | **MANDATORY** | The Central SHALL accept connection parameter update requests from the peripheral. |
| Supervision Timeout | **RECOMMENDED** | Accept supervision timeouts of 2-6 seconds as typically requested by mobile devices. |

### D.5 MTU Considerations

| Requirement | Level | Description |
|-------------|-------|-------------|
| Default MTU Sufficient | **INFORMATIONAL** | The default BLE MTU (23 bytes, 20 byte payload) is sufficient for Control (18 bytes), Request Feedback (1 byte), Keepalive (1 byte), Keepalive Response (16 bytes), and Feedback (19 bytes) reports. MTU negotiation is not required. |
| Accept MTU Exchange | **RECOMMENDED** | If the peripheral initiates MTU exchange, accept it. Larger MTU does not affect report sizes but may improve throughput for other characteristics. |

### D.6 Keepalive Handling

Per the main specification (Section: Keepalive), keepalive is mandatory:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Monitor Keepalive After First Received | **MANDATORY** | Begin keepalive monitoring only after receiving the first Keepalive report (Report ID 4) on the Keepalive characteristic. |
| Check Interval | **MANDATORY** | Check that a keepalive, control, or request feedback report is received at least every 257ms after monitoring begins. |
| Send Keepalive Response | **MANDATORY** | Upon receiving a Keepalive report, immediately send a Keepalive Response report (Report ID 5) containing the host UUID (16 bytes, with the 16-bit manufacturer ID in bytes 0–1 — see Appendix F) on the Keepalive Response characteristic. |
| Disconnect on Missed Reports | **MANDATORY** | Disconnect the BLE connection if 3 consecutive report timeouts occur (no keepalive, control, or request feedback report received within three consecutive 257ms windows). |
| Grace Period Before First Keepalive | **MANDATORY** | Do not enforce keepalive timeout until the first Keepalive report is received. This allows time for connection setup. |

### D.7 Disconnect Handling

Per the main specification (Section: Disconnects):

| Requirement | Level | Description |
|-------------|-------|-------------|
| Process Release Report | **MANDATORY** | Upon any BLE disconnect, the Central shall immediately process a Release Report (all zeros) internally.  |
| Process Drive Disable | **MANDATORY** | After the Release Report internal processing, Disable Drive. |
| Resume Scanning | **MANDATORY** | After handling disconnect, resume scanning for a new peripheral. |
| Clear State | **MANDATORY** | Reset keepalive monitoring state and any cached report data on disconnect. |

### D.8 Error Recovery

| Scenario | Required Action |
|----------|-----------------|
| Service not found after connect | Disconnect, resume scanning |
| Input Report characteristic not found | Disconnect, resume scanning |
| Notification enable fails on Input Report (Control) or Keepalive | Disconnect, resume scanning, except as the row for required security below allows |
| Notification enable fails on Request Feedback | Continue without request feedback (log warning) |
| Notification enable fails because the Peripheral requires security that is not yet in place | Establish the required security and enable notifications again, or disconnect and resume scanning (see D.1) |
| Peripheral does not meet the Central's security requirements | Decline to connect, decline to act on its Control reports, or disconnect (see C.4) |
| Output Report characteristic not found | Continue without feedback (log warning) |
| Request Feedback characteristic not found | Continue without request feedback (log warning) |
| Keepalive characteristic not found | Disconnect, resume scanning |
| Keepalive Response characteristic not found | Disconnect, resume scanning |
| Write to Output Report fails | Log warning, continue operation |
| Write to Keepalive Response fails | Log warning, continue operation |
| Notification received with wrong size | Discard report, log warning, continue |
| BLE disconnect (any reason) | Process Release Report, process Drive Disable, resume scanning |
| Report timeout (3 consecutive misses) | Disconnect BLE, process Release Report, process Drive Disable, resume scanning |

### D.9 UUID Byte Order

This section addresses two distinct UUID byte-order conventions in the spec. They apply to different layers and should not be conflated.

**1. BLE service and characteristic UUIDs (framing layer):** little-endian on the wire.

**2. Application-payload UUIDs (e.g., the Host UUID in the Keepalive Response report):** canonical RFC 4122 byte order (big-endian / network order). Byte 0 of the payload corresponds to the leftmost hex pair of the UUID string form, matching the in-memory representation expected by standard UUID libraries (`CBUUID`, `java.util.UUID`, `uuid.UUID(bytes=...)`, etc.). See the Wheelchair Keepalive Response HID section for the Host UUID definition, including the 16-bit manufacturer ID at bytes 0–1 (see Appendix F).

The remainder of this section describes convention (1) — BLE framing UUIDs.

BLE UUIDs are transmitted and stored in little-endian byte order. The Wheelchair HID Service UUID in various formats:

| Format | Value |
|--------|-------|
| Standard (big-endian) | `10A50001-C4EA-4B47-AE30-A7D9577FC3F9` |
| Byte array (little-endian) | `F9 C3 7F 57 D9 A7 30 AE 47 4B EA C4 01 00 A5 10` |

To derive other UUIDs, replace bytes 12-13 (positions counting from 0) with the short UUID in little-endian:

| Short UUID | Bytes 12-13 | Full UUID |
|------------|-------------|-----------|
| 0x0001 | `01 00` | Service |
| 0x0002 | `02 00` | Report Map |
| 0x0003 | `03 00` | HID Information |
| 0x0004 | `04 00` | HID Control Point |
| 0x0005 | `05 00` | Protocol Mode |
| 0x0006 | `06 00` | Input Report (Control) |
| 0x0007 | `07 00` | Output Report (Feedback) |
| 0x0008 | `08 00` | Input Report (Request Feedback) |
| 0x0009 | `09 00` | Input Report (Keepalive) |
| 0x000A | `0A 00` | Output Report (Keepalive Response) |

### D.10 Summary of Mandatory Requirements (Central)

A compliant Wheelchair HID BLE Central implementation MUST:

1. When BLE Wheelchair HID is active, automatically scan for and connect to peripherals advertising the service UUID, subject to its security policy (see C.0 and C.4)
2. Use active scanning with service UUID filtering
3. State any pairing, bonding or encryption requirements in the manufacturer's vendor document (see C.4)
4. Discover the Wheelchair HID Service
5. Discover and enable notifications on the Input Report characteristic
6. Accept connection parameter updates from the peripheral
7. Monitor keepalive timing only after first Keepalive report is received
8. Disconnect after 3 consecutive report timeouts (257ms windows with no keepalive, control, or request feedback report)
9. Process a Release Report (all zeros) internally on any BLE disconnect
10. Disable Drive internally after the Release Report on disconnect
11. Resume scanning after disconnect or discovery failure
12. Discover and enable notifications on the Keepalive characteristic
13. Discover the Keepalive Response characteristic
14. Send a Keepalive Response report (16-byte host UUID, with the 16-bit manufacturer ID in bytes 0–1 per Appendix F) upon receiving each Keepalive report
15. Reset the keepalive timeout timer upon receiving a control report or request feedback report, in addition to keepalive reports
16. Use Write Without Response to send Keepalive Response reports and, if feedback is implemented, Feedback reports (see D.3)
17. Reset keepalive monitoring state and any cached report data on disconnect (see D.7)

A compliant implementation SHOULD:

18. Provide a system configuration option to enable/disable BLE Wheelchair HID
19. Default to BLE Wheelchair HID disabled if such an option is provided
20. Implement Request Feedback characteristic to receive feedback requests and respond with a full Wheelchair Feedback HID report
21. Support Just Works BLE pairing (see C.4)
22. Resume scanning immediately after an unexpected disconnect, for quick reconnection (see C.3)
23. Discover the Output Report characteristic and, if it is not found, continue without feedback (see D.1)
24. Discard Control reports that are not exactly 18 bytes, and Request Feedback and Keepalive reports that are not exactly 1 byte (see D.3)
25. Avoid requesting specific connection parameters; the peripheral requests its preferred values (see D.4)
26. Accept supervision timeouts of 2-6 seconds (see D.4)
27. Accept an MTU exchange that the peripheral initiates (see D.5)

This summary covers Appendices C and D. The tables in those appendices are authoritative: a requirement marked MANDATORY there applies whether or not it is listed here. The requirements in the main sections and in Appendix F apply as well.

---

## Appendix E: Peripheral Implementation Guidelines

### E.1 Advertising

#### E.1.1 Advertising Data

| Requirement | Level | Description |
|-------------|-------|-------------|
| Advertise Service UUID | **MANDATORY** | Include the Wheelchair HID Service UUID (`10A50001-C4EA-4B47-AE30-A7D9577FC3F9`) in advertising data or scan response. |
| Connectable Advertising | **MANDATORY** | Use connectable undirected advertising (ADV_IND). |
| General Discoverable | **RECOMMENDED** | Set the General Discoverable flag in advertising data. |

#### E.1.2 Advertising Packet Structure

The 31-byte advertising packet limit typically requires splitting data:

**Advertising Packet (ADV_IND):**
| Field | Size | Content |
|-------|------|---------|
| Flags | 3 bytes | `02 01 06` (General Discoverable, BR/EDR Not Supported) |
| Local Name | variable | Short or complete local name |
| TX Power (optional) | 3 bytes | Transmission power level |

**Scan Response:**
| Field | Size | Content |
|-------|------|---------|
| Complete 128-bit Service UUID | 18 bytes | `11 07` + 16-byte UUID (little-endian) |
| Additional data (optional) | remaining | Manufacturer data, etc. |

#### E.1.3 Advertising Intervals

| Platform | Foreground | Background |
|----------|------------|------------|
| iOS | 20-100ms | 1000-2000ms (iOS controlled) |
| Android | 100-1000ms (app controlled) | varies by manufacturer |
| Embedded | 100-500ms recommended | N/A |

| Requirement | Level | Description |
|-------------|-------|-------------|
| Foreground Interval | **RECOMMENDED** | Use 100-200ms for reasonable discovery time when app is active. |
| Background Advertising | **RECOMMENDED** | Continue advertising in background if platform allows. iOS automatically reduces to ~1 second intervals. |

### E.2 GATT Service Structure

#### E.2.1 Service Definition

| Requirement | Level | Description |
|-------------|-------|-------------|
| Primary Service | **MANDATORY** | Implement as a primary service with UUID `10A50001-C4EA-4B47-AE30-A7D9577FC3F9`. |

#### E.2.2 Characteristic Requirements

| Characteristic | UUID | Properties | Requirement |
|----------------|------|------------|-------------|
| Input Report (Control) | `10A50006-...` | Read, Notify | **MANDATORY** |
| Input Report (Request Feedback) | `10A50008-...` | Read, Notify | **RECOMMENDED** |
| Input Report (Keepalive) | `10A50009-...` | Read, Notify | **MANDATORY** |
| Output Report (Feedback) | `10A50007-...` | Write Without Response; Read optional | **RECOMMENDED** |
| Output Report (Keepalive Response) | `10A5000A-...` | Write Without Response; Read optional | **MANDATORY** |
| Report Map | `10A50002-...` | Read | OPTIONAL |
| HID Information | `10A50003-...` | Read | OPTIONAL |
| HID Control Point | `10A50004-...` | Write Without Response | OPTIONAL |
| Protocol Mode | `10A50005-...` | Read, Write Without Response | OPTIONAL |

#### E.2.3 Input Report Characteristic (Control)

| Requirement | Level | Description |
|-------------|-------|-------------|
| Read Property | **MANDATORY** | Support reads so the Central can poll the current report value. |
| Notify Property | **MANDATORY** | Support notifications for sending Control reports. |
| CCCD | **MANDATORY** | Include Client Characteristic Configuration Descriptor (UUID `0x2902`) to allow Central to enable notifications. On iOS (CoreBluetooth), the CCCD is added automatically for `.notify` characteristics. |
| Report Size | **MANDATORY** | Send exactly 18 bytes per notification. |

#### E.2.4 Input Report Characteristic (Request Feedback)

If the Request Feedback Input Report characteristic is implemented (recommended), it MUST meet these requirements:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Read Property | **MANDATORY** | Support reads so the Central can poll the current report value. |
| Notify Property | **MANDATORY** | Support notifications for sending Request Feedback reports. |
| CCCD | **MANDATORY** | Include Client Characteristic Configuration Descriptor (UUID `0x2902`) to allow Central to enable notifications. On iOS (CoreBluetooth), the CCCD is added automatically for `.notify` characteristics. |
| Report Size | **MANDATORY** | Send exactly 1 byte per notification. |

#### E.2.5 Input Report Characteristic (Keepalive)

The Keepalive Input Report characteristic MUST meet these requirements:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Read Property | **MANDATORY** | Support reads so the Central can poll the current report value. |
| Notify Property | **MANDATORY** | Support notifications for sending Keepalive reports. |
| CCCD | **MANDATORY** | Include Client Characteristic Configuration Descriptor (UUID `0x2902`) to allow Central to enable notifications. On iOS (CoreBluetooth), the CCCD is added automatically for `.notify` characteristics. |
| Report Size | **MANDATORY** | Send exactly 1 byte per notification. |

#### E.2.6 Output Report Characteristic (Feedback)

If the Output Report characteristic is implemented (recommended), it MUST meet these requirements:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Read Property | OPTIONAL | The Peripheral may support reads of the last feedback value. A Peripheral that does not keep the last value may answer a read with no value, or may leave out the Read property. |
| Write Without Response | **MANDATORY** | Accept writes without response for lowest latency. |
| Report Size | **RECOMMENDED** | Validate incoming writes are exactly 19 bytes. |
| No Write With Response | **RECOMMENDED** | Do not require Write With Response; Centrals will use Write Without Response. |

#### E.2.7 Output Report Characteristic (Keepalive Response)

The Keepalive Response Output Report characteristic MUST meet these requirements:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Read Property | OPTIONAL | The Peripheral may support reads of the last keepalive response value. A Peripheral that does not keep the last value may answer a read with no value, or may leave out the Read property. |
| Write Without Response | **MANDATORY** | Accept writes without response for lowest latency. |
| Report Size | **MANDATORY** | Validate incoming writes are exactly 16 bytes (host UUID). |
| No Write With Response | **RECOMMENDED** | Do not require Write With Response; Centrals will use Write Without Response. |

### E.3 Data Transmission

#### E.3.1 Sending Control Reports

| Requirement | Level | Description |
|-------------|-------|-------------|
| Use Notifications | **MANDATORY** | Send Control reports as notifications on the Input Report characteristic. |
| Report Format | **MANDATORY** | Send exactly 18 bytes: 2 bytes (x, y) + 16 bytes (4 × uint32 bitfields). |
| Byte Order | **MANDATORY** | Use little-endian byte order for all packed multi-byte numeric fields in HID reports (e.g., the four `UInt32` bitfields in the Control report, and the three `UInt32` bitfields and the `UInt32` Odometer in the Feedback report). This rule does not apply to opaque byte arrays such as the Host UUID in the Keepalive Response report, which has its own canonical byte order (see the Wheelchair Keepalive Response HID section and Appendix D.9). |
| Wait for CCCD Enable | **MANDATORY** | Do not send notifications until the Central has written `0x0001` to the CCCD. |

#### E.3.2 Sending Request Feedback Reports

| Requirement | Level | Description |
|-------------|-------|-------------|
| Use Notifications | **MANDATORY** | Send Request Feedback reports as notifications on the Request Feedback characteristic. |
| Report Format | **MANDATORY** | Send exactly 1 byte with value `0x01`. |
| Wait for CCCD Enable | **MANDATORY** | Do not send notifications until the Central has written `0x0001` to the CCCD. |

#### E.3.3 Sending Keepalive Reports

| Requirement | Level | Description |
|-------------|-------|-------------|
| Use Notifications | **MANDATORY** | Send Keepalive reports as notifications on the Keepalive characteristic. |
| Report Format | **MANDATORY** | Send exactly 1 byte with value `0x01`. |
| Wait for CCCD Enable | **MANDATORY** | Do not send notifications until the Central has written `0x0001` to the CCCD. |

#### E.3.4 Sending Release Reports

| Requirement | Level | Description |
|-------------|-------|-------------|
| Release Timing | **MANDATORY** | A minimum of 100ms must elapse after sending a Control report before sending a Release report. |

#### E.3.5 Receiving Feedback Reports

If the Output Report characteristic is implemented:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Accept Write Without Response | **MANDATORY** | Process incoming writes on the Output Report characteristic. |
| Report Format | **MANDATORY** | Expect exactly 19 bytes: 3 × uint32 bitfields + 2 × uint8 fields (Speed/Profile, Velocity) + 1 × uint32 Odometer + 1 × uint8 reserved field. |
| Byte Order | **MANDATORY** | Parse multi-byte fields as little-endian. |
| Stale Feedback Handling | **RECOMMENDED** | If the App or Device has been receiving Feedback reports and the reports stop arriving, it should treat the previously received feedback data as stale and should not rely on it for decision-making or display purposes. |

#### E.3.6 Receiving Keepalive Response Reports

The Keepalive Response Output Report characteristic is mandatory:

| Requirement | Level | Description |
|-------------|-------|-------------|
| Accept Write Without Response | **MANDATORY** | Process incoming writes on the Keepalive Response characteristic. |
| Report Format | **MANDATORY** | Expect exactly 16 bytes containing the host UUID. |
| Host Identification | **MANDATORY** | The Peripheral shall use the host UUID from the Keepalive Response report to identify the Wheelchair host WDI implementation. |
| Save Host ID (First Connection) | **MANDATORY** | On first-time connection to a Wheelchair host WDI implementation, after receiving the first Keepalive Response report, save the host ID for subsequent connection checks. |
| Verify Host ID (Subsequent Connections) | **MANDATORY** | On subsequent connections, after receiving the first Keepalive Response report, compare the received host ID against the saved host ID. If the host IDs match, proceed as normal. If they do not match, stop sending all reports (keepalive, control, and request feedback) to trigger a Wheelchair host WDI implementation disconnect. After this particular disconnect delay advertising for 15 seconds. |
| Clear Host ID Mechanism | **MANDATORY** | Provide a mechanism to clear a saved host ID. |
| Display Host ID | **RECOMMENDED** | Provide a way for a user to see the host ID. The full 16-byte host UUID should be displayed (e.g., in standard string form); displaying only a partial form (such as a truncated UUID, hash, or the manufacturer name alone) is not sufficient. |
| Manufacturer ID Extraction | OPTIONAL, except as described | The Peripheral may parse bytes 0–1 of the host UUID as a big-endian 16-bit unsigned integer to obtain the manufacturer ID (see Appendix F). Required before the Peripheral interprets or generates `WDI Vendor Specific1` or `WDI Vendor Specific2` bits (see WDI Vendor Specific Bit Interpretation). |
| Display Manufacturer | **RECOMMENDED** | If a manufacturer ID is recognized, the Peripheral should display the manufacturer name in addition to the host ID. The manufacturer name shall not be used as a substitute for displaying the host ID. Treat `0x0000` and unrecognized IDs as "unknown manufacturer" rather than as an error. |

### E.4 Keepalive Transmission

Keepalive is mandatory. It allows the Central to detect peripheral failures and stop the wheelchair.

| Requirement | Level | Description |
|-------------|-------|-------------|
| Keepalive Report | **MANDATORY** | Send Keepalive reports (Report ID 4) on the Keepalive characteristic to indicate the connection is active. |
| Transmission Rate | **MANDATORY** | The App or Device shall send a Keepalive report every ~233ms. Sending a control report or request feedback report resets the keepalive timer. If a control report or request feedback report has been sent since the last keepalive timer reset, no keepalive report is required until 233ms after the most recent sent report (keepalive, control, or request feedback). Control reports and request feedback reports are not constrained by the 233ms keepalive interval. Control reports may be sent at any rate, subject to release report timing requirements (see Sending Release Reports). Request feedback reports have their own recommended interval (see Request Feedback Timing). (Provides 24ms margin before 257ms Central timeout.) |
| Continuous Liveness | **MANDATORY** | The App or Device shall ensure the host receives at least one report (keepalive, control, or request feedback) every 233ms. If no control or request feedback report is being sent, send Keepalive reports to maintain the connection. |
| Expect Keepalive Response | **MANDATORY** | Upon sending a Keepalive report, expect to receive a Keepalive Response report (16-byte host UUID) from the Central. |

**Keepalive Timing Example (no control reports being sent):**
```
0ms    - Send Keepalive report (0x01)
        - Receive Keepalive Response (16-byte host UUID)
233ms  - Send Keepalive report (0x01)
        - Receive Keepalive Response (16-byte host UUID)
466ms  - Send Keepalive report (0x01)
        - Receive Keepalive Response (16-byte host UUID)
...
```

**Keepalive Timing Example (control reports resetting the timer):**
```
0ms    - Send Keepalive report (0x01)
        - Receive Keepalive Response (16-byte host UUID)
100ms  - Send Control report (resets keepalive timer)
300ms  - Send Control report (resets keepalive timer)
500ms  - Send Control report (resets keepalive timer)
...    - No Keepalive needed while Control reports are sent less than 233ms apart
733ms  - No Control report sent for 233ms, send Keepalive report (0x01)
        - Receive Keepalive Response (16-byte host UUID)
```

### E.5 Connection Parameters

#### E.5.1 Parameter Requests

| Requirement | Level | Description |
|-------------|-------|-------------|
| Request Appropriate Interval | **RECOMMENDED** | Request connection interval of 15-30ms for responsive HID control. |
| Accept Central's Decision | **MANDATORY** | The Central may accept or reject parameter requests. Continue operation regardless. |

#### E.5.2 Recommended Parameters

| Parameter | Recommended Value | Rationale |
|-----------|-------------------|-----------|
| Connection Interval | 15-30ms | Low latency for joystick responsiveness |
| Slave Latency | 0 | No skipped events for real-time control |
| Supervision Timeout | 2000-4000ms | Tolerates brief interference |

#### E.5.3 iOS-Specific Considerations

iOS enforces strict connection parameter requirements. Requests outside these bounds will be rejected:

| Parameter | iOS Requirement |
|-----------|-----------------|
| Interval Min | ≥15ms (12 × 1.25ms) |
| Interval Max | ≥Interval Min; for low-latency HID, use ≤30ms |
| Slave Latency | ≤30 |
| Supervision Timeout | 2-6 seconds |
| Timeout Constraint | Supervision Timeout > Interval Max × (Slave Latency + 1) × 2 |

**Recommended iOS-compatible parameters:**
- Interval Min: 15ms
- Interval Max: 30ms  
- Slave Latency: 0
- Supervision Timeout: 4 seconds

### E.6 Pairing and Security

Pairing, bonding and encryption are the choice of whoever makes the Peripheral. This specification neither requires nor forbids them, and a Peripheral that uses none of them is compliant. A Central and a Peripheral whose requirements do not match may be unable to work together, even though each complies with this specification.

| Requirement | Level | Description |
|-------------|-------|-------------|
| Maker's Choice | OPTIONAL | The Peripheral MAY require pairing by any method, bonding, encryption on any of its characteristics, or any combination of these. The Peripheral MAY also require none of them. |
| Initiating and Responding | OPTIONAL | The Peripheral MAY request pairing and MAY respond to pairing initiated by the Central. |
| Just Works Pairing | **RECOMMENDED** | The Peripheral SHOULD support Just Works BLE pairing, so that Centrals and Peripherals from different manufacturers share one method that needs no display or keypad. A Peripheral whose security policy calls for a stronger method is not required to accept Just Works. |
| Unmet Requirements | OPTIONAL | If a Central does not meet the Peripheral's security requirements, the Peripheral MAY withhold its reports, including Keepalive reports, or MAY disconnect. This is an exception to the keepalive requirement, as a host ID mismatch is (see E.3.6). A Peripheral that has not yet sent a Keepalive report cannot count on the keepalive timeout to end the connection, because the Central enforces it only after the first Keepalive report (see D.6). If the Central disconnects because the Peripheral does not meet the Central's requirements (see C.4), the Peripheral handles it like any other disconnect (see E.7). |
| Document Requirements | **MANDATORY** | The maker of a Peripheral that requires pairing, bonding or encryption SHALL state those requirements in its vendor document or product documentation. |
| Host ID Check and Pairing | **INFORMATIONAL** | The host ID check (see E.3.6) relies on the Keepalive and Keepalive Response reports. If those reports can only be exchanged after pairing, the App or Device cannot check the host ID until pairing is complete, and a user may be asked to pair with a host that the App or Device then refuses. |
| Pairing and Keepalive Timing | **INFORMATIONAL** | The Central's keepalive timeout keeps running during pairing (see C.4). Once the Peripheral has sent its first Keepalive report, it has to keep sending reports while pairing completes. |

### E.7 Disconnect Handling

| Requirement | Level | Description |
|-------------|-------|-------------|
| Resume Advertising | **MANDATORY** | Upon disconnect, resume advertising to allow reconnection. |
| Host ID Mismatch Advertising Delay | **MANDATORY** | After a disconnect triggered by a host ID mismatch, delay advertising for 15 seconds before resuming. |
| Clear CCCD State | **RECOMMENDED** | Reset notification enable state on disconnect; wait for Central to re-enable after reconnection. |
| Notification State With Bonding | **INFORMATIONAL** | Where a bond exists, a platform may keep the notification enable state between connections by itself. The Central still enables notifications on every connection (see D.1). |
| Persist User State | **RECOMMENDED** | Maintain application state (e.g., joystick calibration) across disconnects if appropriate. |

### E.8 Error Handling

| Scenario | Required Action |
|----------|-----------------|
| CCCD not enabled | Do not send notifications; wait for Central to enable |
| Central does not meet the Peripheral's security requirements | Withhold reports or disconnect (see E.6); resume advertising after a disconnect |
| Write received with wrong size | Discard, optionally log warning |
| Connection lost | Resume advertising |
| Notification send fails | Log warning, retry on next report cycle |
| Central disconnects during operation | Resume advertising immediately |

### E.9 Summary of Mandatory Requirements (Peripheral)

A compliant Wheelchair HID BLE Peripheral implementation MUST:

1. Advertise the Wheelchair HID Service UUID (in advertising packet or scan response)
2. Use connectable undirected advertising
3. Implement the Input Report characteristic with Notify property and CCCD
4. Send Control reports as exactly 18 bytes in little-endian format
5. Send Request Feedback reports as exactly 1 byte with value `0x01`, on a characteristic with Notify property and CCCD (if implemented)
6. Send Keepalive reports as exactly 1 byte with value `0x01`
7. Wait for CCCD enable before sending notifications
8. State any pairing, bonding or encryption requirements in its vendor document or product documentation (see E.6)
9. Accept Write Without Response on Output Report characteristic (if implemented), expecting Feedback reports of exactly 19 bytes parsed as little-endian
10. Resume advertising upon disconnect
11. Wait a minimum of 100ms after sending a Control report before sending a Release report
12. Implement Keepalive Input Report characteristic with Notify property and CCCD
13. Send a Keepalive report every ~233ms; sending a control or request feedback report resets the keepalive timer (control reports and request feedback reports are not constrained by the 233ms keepalive interval; control reports may be sent at any rate subject to release report timing requirements and request feedback reports have their own recommended interval)
14. Implement Keepalive Response Output Report characteristic
15. Accept Keepalive Response reports (16-byte host UUID) from the Central, and validate that each write is exactly 16 bytes
16. Use the host UUID from the Keepalive Response to identify the Wheelchair host WDI implementation
17. On first-time connection, save the host ID after receiving the first Keepalive Response report
18. On subsequent connections, compare received host ID against saved host ID; if mismatch, stop sending all reports to trigger disconnect
19. After a host ID mismatch disconnect, delay advertising for 15 seconds
20. Provide a mechanism to clear a saved host ID
21. Implement the Wheelchair HID Service as a primary service (see E.2.1)
22. Support the Read property on every Input Report characteristic it implements (see E.2.3 to E.2.5)
23. Continue operation whether the Central accepts or rejects a connection parameter request (see E.5.1)
24. Extract the manufacturer ID before interpreting or generating vendor-specific bits (see E.3.6)

A compliant implementation SHOULD:

25. Implement Output Report characteristic to receive feedback
26. Implement Request Feedback Input Report characteristic to request feedback from the Central
27. Provide a way for a user to see the host ID; the full 16-byte host UUID should be displayed (the manufacturer name alone is not sufficient)
28. If feedback reports have been received and stop arriving, treat previously received feedback data as stale
29. If a recognized manufacturer ID is present in bytes 0–1 of the host UUID, display the manufacturer name in addition to the host ID (the manufacturer name shall not be used in place of the host ID) (see Appendix F)
30. Support Just Works BLE pairing (see E.6)
31. Set the General Discoverable flag in advertising data (see E.1.1)
32. Use an advertising interval of 100-200ms when the app is active (see E.1.3)
33. Continue advertising in the background if the platform allows (see E.1.3)
34. Validate that incoming Feedback writes are exactly 19 bytes (see E.2.6)
35. Avoid requiring Write With Response on the two Output Report characteristics; Centrals use Write Without Response (see E.2.6 and E.2.7)
36. Request a connection interval of 15-30ms (see E.5.1)
37. Reset the notification enable state on disconnect, and wait for the Central to enable notifications again after reconnection (see E.7)
38. Maintain application state (e.g., joystick calibration) across disconnects if appropriate (see E.7)

This summary covers Appendix E. The tables in that appendix are authoritative: a requirement marked MANDATORY there applies whether or not it is listed here. The requirements in the main sections and in Appendix F apply as well.

---

## Appendix F: Manufacturer IDs

### Description

The first two bytes of the host UUID (bytes 0–1 of the Keepalive Response report payload) encode a 16-bit manufacturer ID in big-endian order. This identifies the wheelchair manufacturer that produced the Wheelchair host WDI implementation. Apps and Devices may extract this value to display the manufacturer name, filter known hosts, or apply manufacturer-specific behavior.

The remaining 14 bytes of the host UUID provide uniqueness across hosts from the same manufacturer, while preserving the RFC 4122 version 4 and variant markers (see Host UUID Requirements in the Wheelchair Keepalive Response HID section).

### Format

| Field | Size | Position | Encoding |
|-------|------|----------|----------|
| Manufacturer ID | 2 bytes (16 bits) | Bytes 0–1 of host UUID | Big-endian unsigned integer |

In standard UUID string form (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`), the manufacturer ID appears as the first four hex digits. For example, a host UUID of `1234ABCD-EF01-4567-89AB-CDEF01234567` encodes manufacturer ID `0x1234`.

### Reserved Values

| ID / Range | Purpose |
|------------|---------|
| `0x0000` | Unknown / unassigned manufacturer |
| `0x0001` – `0x000A` | Reserved for testers and development use |
| `0x10A5` | Reserved (matches the first two bytes of the Wheelchair HID Service UUID base `10A50001-C4EA-4B47-AE30-A7D9577FC3F9`; reserved to avoid visual confusion between host UUIDs and service UUIDs) |

Manufacturers shall not be assigned any reserved value.

### Assigned Manufacturer IDs

| ID | Manufacturer |
|----|--------------|
| `0x000B` | LUCI Mobility, Inc. |
| `0x000C` | LifeDrive Mobility, LLC |

### Registry

This appendix maintains the authoritative registry of Wheelchair HID manufacturer IDs. The registry is intentionally separate from existing 16-bit registries (such as Bluetooth SIG Company Identifiers and USB-IF Vendor IDs) because Wheelchair HID hosts may support Bluetooth LE, USB, or both, and a transport-specific registry would not cover all implementations.

Requests for assignment of a manufacturer ID may be submitted to the maintainers of this specification. At most one manufacturer ID shall be assigned per manufacturer. Assigned IDs shall be stable for the lifetime of the manufacturer.

### App and Device Behavior

| Requirement | Level | Description |
|-------------|-------|-------------|
| Parse Manufacturer ID | OPTIONAL, except as described | Apps and Devices may parse bytes 0–1 of the host UUID as a big-endian 16-bit unsigned integer to obtain the manufacturer ID. Required before an App or Device interprets or generates `WDI Vendor Specific1` or `WDI Vendor Specific2` bits (see WDI Vendor Specific Bit Interpretation). |
| Display Manufacturer | **RECOMMENDED** | When a recognized manufacturer ID is present, Apps and Devices should display the manufacturer name in addition to the host ID. The manufacturer name shall not be used as a substitute for displaying the host ID. |
| Handle Unknown IDs | **MANDATORY** | Apps and Devices shall treat `0x0000` and any unrecognized manufacturer ID as "unknown manufacturer" rather than as an error. The registry may grow over time, so unrecognized IDs are expected. |
| Do Not Use For Identity | **MANDATORY** | Apps and Devices shall continue to use the full 16-byte host UUID, not the manufacturer ID alone, for host identity (save / compare per the Keepalive section). |

### Wheelchair Host WDI Implementation Behavior

| Requirement | Level | Description |
|-------------|-------|-------------|
| Use Assigned ID | **MANDATORY** | A Wheelchair host WDI implementation from a manufacturer that has been assigned a manufacturer ID shall use that ID in bytes 0–1 of its host UUID. |
| Use 0x0000 If Unassigned | **MANDATORY** | A Wheelchair host WDI implementation from a manufacturer that has not been assigned a manufacturer ID shall use `0x0000` in bytes 0–1 of its host UUID. |
| Stable ID | **MANDATORY** | The manufacturer ID shall remain constant for the lifetime of the Wheelchair host WDI implementation (consistent with the Host UUID being constant for the lifetime of the implementation). |

---

## Version History
- 3.4 The Odometer in the Wheelchair Feedback HID report is now a UInt32 holding the lifetime distance traveled by the wheelchair in meters, where 3.3 had a UInt8 with no defined unit. The Odometer occupies bytes 14–17 of the Feedback report payload, in little-endian byte order: the byte that held the UInt8 Odometer and the three reserved bytes that followed it. One reserved byte remains, where 3.3 had four. The velocity units were changed to m/s from mph. The Feedback report size is unchanged at 19 bytes, so the default BLE MTU remains sufficient (D.5). Added the Odometer section: 1 count is 1 meter, a fraction of a meter is rounded down, 0 is unknown or unavailable, forward and reverse travel both add, and the value stays at `0x7FFFFFFF` and does not wrap. Bit 31 of the Odometer is not usable and shall be 0, as for every 32-bit field in the Feedback report. Updated the Feedback report in the descriptor in Appendix A: the Odometer is declared as one 32-bit field with a Logical Maximum of `0x7FFFFFFF`, and usages `0x37` to `0x39` (Reserved2 to Reserved4) are no longer used. Updated the Report Format row in E.3.5, and added the Odometer to the examples in the Byte Order row of E.3.1. No other report changed. An App or Device written for 3.3 still receives a 19-byte Feedback report and reads the low byte of the Odometer where the UInt8 Odometer was. A Wheelchair host WDI implementation that sent 0 for the Odometer and the reserved bytes under 3.3 sends a valid 3.4 report, with the Odometer unknown. Bytes 2–15 of the host UUID may be cryptographically random or derived from a unique hardware identifier of the host; the RFC 4122 version 4 and variant markers are kept, and the host UUID still remains constant for the lifetime of the Wheelchair host WDI implementation. To match, the host UUID is now called unique where 3.3 called it cryptographically unique, and it shall have the form of an RFC 4122 version 4 UUID where 3.3 said it shall be a valid RFC 4122 version 4 (random) UUID. The Read property of the Output Report (Feedback) and Output Report (Keepalive Response) characteristics is now optional, where 3.3 required it (D.2, E.2.2, E.2.6, E.2.7, E.9). The Read property of the Input Report characteristics is still required. Clarified that the manufacturer ID has to be extracted before vendor-specific bits are interpreted or generated, as the WDI Vendor Specific Bit Interpretation sections already required (E.3.6, E.9, Appendix F). Clarified that resuming the scan after a disconnect is mandatory and that only resuming it immediately is recommended (C.3). The D.8 row for a failed notification enable on Input Report (Control) or Keepalive now allows for the row on required security. The SHOULD lists in D.10 and E.9 now list every requirement marked RECOMMENDED in Appendices C, D and E; this adds no requirement. Items 5, 6, 12 and 15 of the MUST list in E.9 now name three details that the tables of Appendix E already made mandatory: the Notify property and CCCD of the Keepalive and Request Feedback characteristics, the value `0x01` of a Keepalive and a Request Feedback report, and the check that a Keepalive Response write is exactly 16 bytes. D.9 no longer names `System.Guid` among its examples of UUID libraries, because its byte-array form does not keep the big-endian byte order for the first three groups of a UUID.
- 3.3 Pairing, bonding and encryption are now the choice of each manufacturer or maker, for Centrals and Peripherals alike. The specification no longer requires or forbids any of them. Removed the requirements that a Central shall not require bonding, shall accept unencrypted connections, shall support and initiate Just Works BLE pairing, and shall not require other forms of pairing (C.4). Removed the requirements that a Peripheral shall not require pairing or bonding other than Just Works BLE pairing, shall support and function with Just Works BLE pairing, and shall not require encryption on the Input or Output Report characteristics (E.6). Just Works BLE pairing is now recommended for both. A manufacturer that requires pairing, bonding or encryption shall state those requirements in its vendor document or product documentation. A Central and a Peripheral whose requirements do not match may be unable to work together, and either one may decline, withhold its reports or disconnect when its requirements are not met. Automatic Operation (C.0) now allows for the implementation's security policy. A Central may establish required security before it enables notifications, may enable notifications in any order, and may wait to enable them (D.1, D.8). D.8 now separates a failed notification enable on Request Feedback, which D.1 already let the Central continue without. Added informational notes on keepalive timing during pairing (C.4, E.6), on the host ID check when reports are protected (E.6), and on notification state where a bond exists (E.7). Added security rows to the error tables in D.8 and E.8. Bit 31 of every 32-bit field in the Control and Feedback reports is now not usable and shall be 0, because the descriptor in Appendix A declares a Logical Maximum of `0x7FFFFFFF` for those fields and a value with bit 31 set lies outside it. No function was assigned to bit 31 in 3.2. The placeholder "Seat Reserved for future use2" moved from Control Standard1 bit 31 to Control Standard2 bit 1, which was reserved. The vendor specific text now speaks of bits 1–30 (Control) and bits 0–30 (Feedback). Completed the summaries in D.10 and E.9 with mandatory requirements that the tables already contained (D.3, D.7, E.2.1, E.2.3 to E.2.7, E.3.5, E.5.1) and stated that the tables are authoritative; the items in D.10 after item 3 and the recommended items in E.9 are renumbered. The Display Manufacturer row in E.3.6 now says "should", to match its RECOMMENDED level and Appendix F. The full 16-byte host UUID should now be displayed, where 3.2 said it shall be: the wording changed in the Keepalive section, in the Display Host ID row of E.3.6 and in E.9, which already listed it as recommended. To match, the Manufacturer ID Extraction section now requires the full host UUID for save and compare, and no longer for display. The Disconnects section no longer says "or any other HID": the Wheelchair host WDI implementation shall handle every disconnect from Wheelchair HID. Editorial fixes: the Release Report heading is now a subsection of Wheelchair Control HID, and two table cells for Headlights are repaired. An implementation that complied with 3.2 also complies with 3.3, provided it does not use bit 31 of a 32-bit field.
- 3.2 The first two bytes of the host UUID in the Keepalive Response report now encode a 16-bit manufacturer ID (big-endian). The remaining 14 bytes continue to provide cryptographic uniqueness. Clarified that the host UUID is transmitted in big-endian / network byte order. The Host UUID remains a valid RFC 4122 version 4 UUID. Apps and Devices may extract the manufacturer ID to identify the wheelchair manufacturer. Added Appendix F: Manufacturer IDs, with reserved values (`0x0000` unknown, `0x0001`–`0x000A` testers, `0x10A5` reserved due to conflict with the service UUID base), an assignment registry, and initial assignments (`0x000B` LUCI Mobility, Inc.; `0x000C` LifeDrive Mobility, LLC). Clarified throughout that the manufacturer name shall not be used as a substitute for displaying the host ID — Apps and Devices should display the full 16-byte host UUID, and may display the manufacturer name in addition. Updated Keepalive section, Wheelchair Keepalive Response HID section, and Appendices D and E. Scoped the "little-endian for multi-byte fields" rule in E.3.1 to packed numeric fields, and revised Appendix D.9 to distinguish BLE framing UUIDs (little-endian) from application-payload UUIDs (big-endian / canonical RFC 4122). Extracted LUCI vendor-specific bit assignments (Control `WDI Vendor Specific1` bits 1–2 and Feedback `WDI Vendor Specific1` bits 0–3) into a separate vendor document (`luci.md`); the corresponding bit positions in the main spec are now Reserved for future use. Added a `### WDI Vendor Specific Bit Interpretation` subsection to both the Wheelchair Control HID and Wheelchair Feedback HID sections, clarifying that Vendor Specific bits form a per-manufacturer namespace — every manufacturer has full independent access, including pairing the Modifier bit (in Control) with their own bit assignments per the `0+X` convention used in Standard1, with the manufacturer defining what those pairings mean — and that the 16-bit manufacturer ID in the Host UUID identifies which manufacturer's vendor document applies.
- 3.1 Revised recommended Request Feedback Report interval to greater than 0.750 seconds.
- 3.0 Control reports and request feedback reports now reset the host's 257ms keepalive timeout timer, in addition to keepalive reports. On the app/device side, sending a control report or request feedback report resets the 233ms keepalive transmission timer, reducing unnecessary keepalive transmissions during active control. Changed disconnect threshold from 2 consecutive missed keepalives to 3 consecutive report timeouts. On host ID mismatch, the app or device shall now stop sending all reports (keepalive, control, and request feedback), not just keepalive reports. Added recommendation that apps and devices should treat feedback data as stale if feedback reports stop arriving. Updated Keepalive section, Wheelchair Feedback HID section, and Appendices D and E.
- 2.9 Added Profile Up (bit 11) and Profile Down (bit 15) to Control report Standard1.
- 2.8 Added Bluetooth LE host ID handling requirements for apps and devices. For first-time connections, apps/devices shall save the host ID after receiving the first Keepalive Response. For subsequent connections, apps/devices shall compare the received host ID against the saved host ID; if mismatch, stop sending Keepalives to trigger disconnect, then delay advertising for 15 seconds. Apps/devices shall provide a mechanism to clear a saved host ID and should provide a way for users to see some form of the host ID. Added Just Works BLE pairing requirement. Updated Appendices C, D and E.
- 2.7 Changed host Keepalive check interval from 260ms to 257ms (24ms margin from 233ms transmission rate). Added Wheelchair Keepalive Response HID report (Report ID 5). The host shall send a Keepalive Response containing a cryptographically unique 16-byte host UUID in response to receiving a Keepalive report. The App or Device shall use the Keepalive Response to identify the Wheelchair host WDI implementation. Added UUID 10A5000A for Keepalive Response Output Report characteristic. Updated Appendices D and E with Keepalive Response requirements.
- 2.6 Clarified that Apps and Devices must begin sending Keepalive reports after a stable connection is established. Clarified that for both Bluetooth LE and USB connections, disconnects shall be treated as a Release Report and Disable Drive. Clarified that for Bluetooth LE missed Keepalives, the behavior is also Release Report and Disable Drive (consistent with USB). Updated Central implementation language in Appendix D to clarify internal processing of Release Report and Drive Disable on disconnect.
- 2.5 Changed Keepalive from optional to mandatory. Apps and Devices shall send Keepalive reports every ~233ms; host timeout changed to 260ms (provides 27ms margin). Added recommended 1.17s interval for periodic Request Feedback reports. Timing values chosen to avoid transmission collisions. Centrals and Peripherals shall implement the Keepalive characteristic. Updated requirements in Appendices D and E accordingly.
- 2.4 Combined Profile and Speed UInt8 fields into single Speed/Profile packed byte (high nibble = speed, low nibble = profile; 0 = unknown, 1–15 = valid). Defined Velocity byte encoding (high nibble = whole mph, low nibble = tenths of mph; 0–9 valid, 0xA–0xF reserved; range 0.0–15.9 mph). Reordered fields: Speed/Profile, Velocity, Odometer. Added one additional reserved byte. Report size unchanged at 19 bytes.
- 2.3 Extended Keepalive support to USB connections. If Keepalives are used over USB and two consecutive keepalives are missed, the host shall treat this as a Release Report and Disable Drive.
- 2.2 Revised Wheelchair Feedback HID Descriptor format. Changed from 4×UInt32 (16 bytes) to 3×UInt32 + 7×UInt8 (19 bytes): WDI Standard, WDI Vendor Specific1, WDI Vendor Specific2, Profile, Speed, Odometer, Velocity, and 3 reserved bytes. Consolidated WDI Standard1 and Standard2 into single WDI Standard. Removed Profile and Speed bit flags (now UInt8 fields). Added Standard bits 12-14: No Movement Restriction, Limited Speed, No Movement.
- 2.1 Added Wheelchair Keepalive HID report (Report ID 4). Moved Keepalive from Control Standard1 bit 11 to its own report. Control Standard1 bit 11 is now reserved for future use.
- 2.0 Feedback reports shall always be full reports. Unknown or unavailable bits shall be set to 0.
- 1.9 Added Wheelchair Request Feedback HID report (Report ID 3). Moved Request Feedback from Control Standard1 bit 15 to its own report. Control Standard1 bit 15 is now reserved for future use.
- 1.8 Added Release Report requirement to Appendix E.
- 1.7 Updated Disconnect section. Added Appendix C, D and E.
- 1.6 Fixed typo.
- 1.5 Added Bluetooth LE UUID Appendix B.
- 1.4 Removed modifiers from Feedback bit flags and revised entries that used them.
- 1.3 added LUCI temporary mapping.
- 1.2 initial attempt at a Wheelchair HID Descriptor.
- 1.1 removed vendor id. Vendor specific will be assigned unique bits and modifier can also be used. Revised the Wheelchair Feedback Frequency section.
- 1.0 initial version.