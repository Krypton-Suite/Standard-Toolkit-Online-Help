# KryptonDateRangePicker

`KryptonDateRangePicker` is an original Krypton editor in `Krypton.Toolkit`. It shows a committed inclusive range and edits a draft in a palette-drawn popup. This control was designed and implemented independently. DevExpress documentation was not used beyond the functional concepts already listed in issue [#4725](https://github.com/Krypton-Suite/Standard-Toolkit/issues/4725). No DevExpress source, binaries, assets, or implementation details were used. Rendering and assets come from Krypton Toolkit or are original to this control.

## Overview

Consumers need one control that stores a start and an end, offers presets, and can include a time of day. The closed editor shows the committed range and can parse a typed range. The popup edits a draft. Apply writes the draft back to `Value`. Cancel, Escape, and a click outside discard the draft.

The range model does not reference `System.Windows.Forms`. The picker and the popup call it.

| Piece | Role |
| --- | --- |
| `KryptonDateRange` | Immutable inclusive range. Public. Not a record. |
| `KryptonDateRangeEngine` | Validation, week and month bounds, clamping. Internal. |
| `KryptonDateRangePreset` | Preset base. Calculated when selected, not when constructed. |
| `KryptonDateRangePicker` | Closed editor. Committed value, events, binding. |
| `VisualDateRangePopup` | Internal draft popup. Presets, calendar, time, Apply / Cancel. |
| `KryptonMonthCalendar` | Reused calendar. Anchor clicks and endpoint bars are opt-in. |

## Committed value and draft

`Value` is the committed range. `null` is an empty selection and is the default.

Opening the popup copies `Value` into a draft. Calendar clicks, presets, the Clear button, and the time editors change only the draft. Apply validates the draft, assigns `Value`, and raises the committed events. Cancel, Escape, and an outside click dispose the popup and do not raise `ValueChanged`.

Reopening copies the latest `Value` again. If `Value`, `StartDate`, `EndDate`, `MinDate`, or `MaxDate` changes while the popup is open, the draft is replaced from the new committed value. Apply cannot write a stale draft over that change.

Clear sets the draft to `null`. Apply is still required to commit the empty selection.

## Inclusive range

`KryptonDateRange` stores `Start`, `End`, and `IncludesTime`. `DateTime.Kind` on each endpoint is preserved. The type does not convert between local, UTC, and unspecified.

`TryCreate` returns false when the start is after the end. `Create` throws `ArgumentOutOfRangeException` through `ThrowHelper` in that case. Public setters on the picker also throw. They do not swap the two ends. The popup orders the two clicked dates so the stored start is not after the stored end. Each date keeps the time that belongs to that end of the range.

`InclusiveDayCount` is `(End.Date - Start.Date).Days + 1`. A date-only range from 1 November through 7 November is 7 days.

### Exclusive upper bound

Date-only filters treat the end date as a whole calendar day:

```csharp
KryptonDateRange range = KryptonDateRange.Create(start, end, false);
bool included = instant >= range.Start.Date && instant < range.ExclusiveUpperBound;
```

`ExclusiveUpperBound` is midnight on the day after `End`, with `DateTimeKind.Unspecified`. When `End` is `DateTime.MaxValue.Date`, the bound is `DateTime.MaxValue` because the next day does not exist.

When `IncludesTime` is true, `End` is an exact instant. Filter with `instant >= range.Start && instant <= range.End`. `ExclusiveUpperBound` is `End` itself in that case. Do not add a day.

### Date-only and date-time

`ShowTime` false stores each endpoint as unspecified midnight and the editor shows dates only. Turning time off replaces the committed range with `ToDateOnly()` and raises `ValueChanged` when the stored value changes.

Turning time on replaces the committed range with `ToDateTime()`. The start becomes 00:00:00.000 on its date. The end becomes the last tick of its date. Each endpoint keeps its `DateTime.Kind`. `ValueChanged` is raised when the stored value changes.

A same-day range whose start time is after its end time is invalid. The popup leaves the times as entered and keeps Apply disabled. It does not rewrite them.

## Limits

`MinDate` and `MaxDate` default to `DateTimePicker.MinimumDateTime` and `DateTimePicker.MaximumDateTime`.

Assigning `Value` outside that window throws. A new limit that still overlaps the committed range clamps the range into the window. Date-only compares calendar dates. Date-time clamps the exact instants. If clamping would make the start after the end, `Value` becomes `null`. One `ValueChanged` is raised. The control does not keep an invalid range.

Presets are calculated unclipped. A preset that lies completely outside the window is omitted from the list. A preset that only partly overlaps is shown as calculated, and Apply stays disabled until the draft is inside the window. Nothing is clipped silently.

For a Gregorian culture the popup calendar uses the absolute `DateTimePicker` limits, so a partial preset can still be highlighted. For any other culture calendar the popup clamps that control to the calendar's supported range. The picker limits decide whether Apply is enabled.

## Presets

Built-in kinds are `KryptonDateRangePresetKind`. The clock date is `DateTime.Today`. Calendar presets use the week, month, or year that contains that date. Rolling presets include that date.

| Kind | Range |
| --- | --- |
| Today, Yesterday | That single day. |
| This Week | Seven days from the resolved first day of the week through the day before the next one. |
| Last Week | The seven days before This Week. |
| This Month, Last Month | Calendar month boundaries. January wraps to December of the previous year. |
| This Year, Last Year | First day through last day of the culture calendar year, including a leap day when that calendar has one. |
| Last 7 / 30 / 90 Days | Today plus the preceding 6 / 29 / 89 days. |
| Custom | No calculation. The draft is left for a manual selection. |

`FirstDayOfWeek` is a `System.Windows.Forms.Day`. `Day.Default` uses the current culture's first day of week. `Day.Sunday` maps to `DayOfWeek.Sunday`. The other members map by adding one, because `Day.Monday` is 0 and `DayOfWeek.Monday` is 1.

With `ShowTime`, a calculated preset runs from 00:00:00.000 on the start date through the last tick of the end date. The kind is taken from the clock date.

`KryptonStandardDateRangePreset` is designer-serializable. `KryptonOffsetDateRangePreset` is the designer-serialized custom range: `StartOffsetDays` and `EndOffsetDays` are whole days added to today, so `-13` through `0` is the fourteen days ending today. `KryptonDelegateDateRangePreset` takes a `Func<KryptonDateRangePresetContext, KryptonDateRange?>` for a calculation the designer cannot store. Return `null` to leave the draft unchanged. The collection editor offers the standard and offset presets.

`KryptonDateRangePresetCollection.ResetToDefaults` installs the built-in set. A fresh control leaves the collection empty so the designer does not serialize it. The first handle creation fills the factory set when the collection is still empty and `PresetsModified` is false. After that, a changed collection is serialized. `ResetPresets` restores the factory set and clears `PresetsModified`.

The list shows `KryptonManager.Strings.DateRangePickerStrings` for a standard preset whose name has not been replaced. A customized name, an offset preset, or a delegate preset shows `Preset.Name`.

## Editor

The closed text is the culture-formatted `start - end`. Times appear only when `ShowTime` is true. An empty `DateFormat` uses the culture short date (`d`). An empty `TimeFormat` uses the culture short time (`t`). `NullText` is shown when `Value` is null. Long text gets a tooltip.

Click the text, or type while the editor is focused, to replace the display. Enter commits a parsed range. Escape restores the previous text. Leaving the control commits a valid range and restores the previous value when the text does not parse. An empty string, or text equal to `NullText`, commits an empty selection. A single date commits that day. Two dates use the same `start - end` text the editor displays. The end must not be earlier than the start. Alt+Down, F4, or the drop-down button opens the popup, committing a valid edit first. The same keys close it without applying. `ReadOnly` keeps the text and does not open the popup. `Enabled == false` uses the disabled palette and closes an open popup without applying.

`DropDownAlign` follows `LeftRightAlignment`. Right-to-left layout flips the placement the same way a context menu does. The popup flips above or below the editor and stays inside the monitor working area.

`TimeIncrement` defaults to 30 minutes and must be greater than zero. It steps the up/down buttons on the time editors. A typed time that parses is kept even when it is not on the increment.

## Popup

The popup is an internal `VisualPopup`. The leading side is a `KryptonListBox` of presets, hidden when `ShowPresets` is false. Beside it is one `KryptonMonthCalendar`. Two months (`CalendarDimensions` 2×1) are used when the working width can hold the measured preferred width. Otherwise one month is used.

The grid uses `CultureInfo.CurrentCulture.Calendar`. A Gregorian culture keeps the existing `DateTime` month layout. Hijri, Um Al Qura, Hebrew, Thai Buddhist, and the other calendars supply the month boundaries, day numbers, and header. The stored range is still a `DateTime`. The popup clamps the calendar control to that calendar's supported range so a narrow calendar such as Um Al Qura is not asked for a year it cannot represent. `KryptonDateRangePresetContext.Calendar` is the same culture calendar, so This Month, Last Month, This Year, and Last Year follow it. Week presets stay seven days from the configured first day of the week.

The time row is two `KryptonDateTimePicker` controls with `Format = Custom` and `ShowUpDown = true`. Their drop-down calendars are not used. The row is hidden when `ShowTime` is false.

Buttons are Clear, Apply, and Cancel. Apply uses the command string. Cancel uses the general Cancel string. Apply stays disabled while the draft is missing the window or the same-day times are inverted. Ctrl+Enter applies. Escape cancels.

DPI changes while the popup is open relayout it. If the handle has already gone, the popup cancels and does not apply. Disposing the picker while the popup is open also cancels.

### Calendar interaction

`AnchorClickSelection` is set only by this popup. A normal `KryptonMonthCalendar` still uses its existing drag selection.

The first click sets a one-day anchor and keeps that day's time when `ShowTime` is on. Moving the mouse previews through the hovered day. The second click fixes the draft. A later click starts again. Arrow keys move focus. While an anchor is pending and Shift is not held, arrows preview from the anchor. Shift+arrows extend using the existing calendar behaviour. Page Up and Page Down change month. Home and End, without Control, move within the display week only while anchor mode is on. Enter and Space act as a click.

### Painting

`EmphasiseSelectionEnds` and `EmphasiseWeekends` are also opt-in. When the range covers more than one day, interior days use the checked state and the two ends use the checked-pressed border. A leading bar is drawn on the start cell and a trailing bar on the end cell. Right-to-left swaps those edges. Focus keeps the existing focus ring. Hover uses the tracking state. Bold days come from `KryptonDateRangePicker.WeekendDays`. Null uses `WeekendDaysFor`: Friday and Saturday for cultures whose region observes that weekend (including `ar-SA` and `fa-IR`), and Saturday and Sunday otherwise. Today keeps the existing today circle.

## Events and binding

Committed changes raise, in order:

1. `StartDateChanged` when the start instant or its `DateTime.Kind` changed.
2. `EndDateChanged` when the end instant or its kind changed.
3. `ValueChanged` once.

`PresetSelected` fires for a draft preset and does not change `Value`. `DropDown` is cancellable (`KryptonDateRangeDropArgs`). `CloseUp` carries `Applied` and the value at close (`KryptonDateRangeCloseArgs`). There is no separate range-selected event.

`Value` is the default binding property. Binding notifications follow `ValueChanged`, so they run on Apply and on a programmatic change, not while the draft is being edited.

Leave formatting enabled. WinForms turns a null source into `DBNull`, and `KryptonDateRangeConverter` turns that back into a null range. Set `Binding.DataSourceNullValue` to null so Apply of an empty selection writes null rather than `DBNull`.

## Accessibility and design time

The picker accessible object reports the name, drop-list role, value text, and the read-only, disabled, and expanded states. The drop-down button is a button child. While the popup is open the calendar is the second child, and each visible day is a cell under that calendar (name, selected, focused, unavailable). The day name uses the display calendar. Other `KryptonMonthCalendar` consumers are unchanged.

The designer provides an action list and a collection editor for `KryptonStandardDateRangePreset` and `KryptonOffsetDateRangePreset`. A fresh drop must not show Modified storage. The toolbox bitmap is original.

Strings live on `KryptonManager.Strings.DateRangePickerStrings` (`KryptonDateRangePickerStrings`), including preset captions, Clear, the time labels, the empty value, and the outside-limits message.

## Keyboard

| Key | Where | Effect |
| --- | --- | --- |
| Typing | Closed editor | Replaces the display. The first character starts a new entry. |
| Enter | Closed editor | Commit the typed range. A range the text cannot parse stays in edit. |
| Escape | Closed editor | Restore the previous text. |
| Alt+Down, F4 | Editor | Open the popup, committing a valid edit first, or close it without applying. |
| Drop-down button | Editor | Same toggle. |
| Arrows | Calendar | Move focus. Preview from the anchor while a first click is pending. |
| Shift+arrows | Calendar | Extend the selection. |
| Home, End | Calendar, anchor mode | Start or end of the display week. |
| Page Up, Page Down | Calendar | Previous or next month. |
| Enter, Space | Calendar | Same as a click. |
| Escape | Popup | Cancel. |
| Ctrl+Enter | Popup | Apply when the draft is valid. |
