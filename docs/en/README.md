<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# datetime

**Dates, times, time zones and durations as text**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Calendar dates and date-times, with the text forms that files and network protocols use. The standard library measures time; this package gives it a calendar.

## Features

- The Gregorian calendar for years 0 to 9999: leap years, weekdays, day of year
- ISO 8601 dates, RFC 3339 date-times and HTTP dates, read and written
- Conversion to and from Unix seconds
- Time zones read from the system's zone files (RFC 9636)
- Durations as text, such as `1h30m0s`, read and written

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add datetime
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `datetime.calendar` | `تاريخ_ووقت.تقويم` | Dates and calendar rules |
| `datetime.date` | `تاريخ_ووقت.تاريخ` | Date-times, parsing and formatting |
| `datetime.timezone` | `تاريخ_ووقت.منطقة_زمنية` | Time zones |
| `datetime.duration_text` | `تاريخ_ووقت.نص_المدة` | Durations as text |
| `datetime.failure` | `تاريخ_ووقت.فشل` | Conversion of duration errors to the standard error type |

## Notes

- Time zone data is not included; the program gives the directory of the zone files.
- Only the Gregorian calendar is provided.

## License

[MIT](../../LICENSE)
