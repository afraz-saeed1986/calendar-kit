# Changelog

Notable changes to calendrix. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 0.1.0

The first release.

### Added

- `@calendrix/core`: a headless calendar with single, range and multiple selection, keyboard navigation, month and year views, several visible months, a time field, time zones, and dates and times as text. The core API is frozen for v1 ([ADR 0020](docs/adr/0020-freeze-core-api-v1.md)).
- `@calendrix/persian`: the Persian (Jalali) calendar, backed by `Intl`.
- `@calendrix/react`, `@calendrix/vue` and `@calendrix/angular`: `DatePicker`, `DateTimePicker` (one date and time, or a range), `Calendar` and `TimeField`, with a popover positioned by Floating UI. Angular works with Angular forms.
- Right-to-left layout and Persian numerals in all three adapters.
- Base styles driven by `--calendrix-*` variables, with a light and a dark theme (`data-theme`).
- Typed text that cannot be selected is not a value ([ADR 0025](docs/adr/0025-validate-typed-dates.md)).
- A documentation site with live demos for all three frameworks, the API reference and the ADRs: https://afraz-saeed1986.github.io/calendar-kit/

### Known limitations

- Pre-alpha. The pickers are tested with axe-core in all three adapters, but not yet by hand with screen readers (NVDA, VoiceOver).
- Persian leap years follow the ICU data of the runtime, and can differ from the official calendar in rare years.
- The unit tests of `@calendrix/angular` run on Angular 21. Angular 22 is supported by the peer range and was tested by hand in a separate project.
