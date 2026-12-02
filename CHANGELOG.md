# RTC Library

FileName:        RTCLib.c and RTCLib.h <br>
Processor:       PICxxxxxx <br>
Complier:        XC8 <br>
Author:          Pedro Sanchez (@mrchunckuee_electronics) <br>
Blog:            http://mrchunckuee.blogspot.com/ <br>
Email:           mrchunckuee.electronics@gmail.com <br>
Description:     Firmware change history, bug fixes, and new version implementation.


## 02/12/2026 _v0.0.3_
Pedro Sanchez (@mrchunckuee_electronics)
### Added
- Support for the PT7C4311 RTC model.
- `DEFAULT_DEVICE_ADDRESS` macro (0xD0); `BQ32000_DEVICE_ADDRESS` is now an alias.

### Changed
- Low-level I2C functions `RTC_WriteByte`, `RTC_ReadByte`, `RTC_WriteBytes`, and `RTC_ReadBytes` now return `bool`.
- `RTC_ReadByte` now returns the read byte through a pointer and reports the operation status.
- `RTC_WriteBytes` now accepts a `const uint8_t *` data buffer.
- `RTC_SetTime` and `RTC_SetDate` now return `bool` and propagate I2C write errors.
- `RTC_StartClock` only writes the seconds register when the oscillator is stopped (extended to DS1307 and PT7C4311).

### Fixed
- Use repeated start (`I2C2_ReStart`) when reading RTC registers.
- Send NACK after single-byte reads.
- Propagate I2C read failures in `RTC_GetTime` and `RTC_GetDate`.
- Validate year BCD encoding and restrict the valid year range to 2020-2099.
- Documentation of all public functions updated to match the new return values.

<br>
<br>

***


## 23/11/2026 _v0.0.2_
Pedro Sanchez (@mrchunckuee_electronics)
### Changed
- Optimized RTC_StartClock for BQ32000 model. If STOP == 0, the register is not modified: this avoids resetting the crystal each time the device is powered on.

<br>
<br>

***


## 17/05/2026 _v0.0.1_
Pedro Sanchez (@mrchunckuee_electronics)
### Notes
- Support for BQ32000, DS1307, or DS3231 (in this version I have only tested with the BQ32000).
### Added
- Created library


<br>
<br>

***


