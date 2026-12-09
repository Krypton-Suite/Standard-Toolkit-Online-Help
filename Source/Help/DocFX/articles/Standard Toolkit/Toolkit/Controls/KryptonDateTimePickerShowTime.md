# KryptonDateTimePicker.ShowTime

Optional time of day on `KryptonDateTimePicker` (issue #4724). The date and the time are the existing `Value`. `ShowTime` only changes what is painted and what the drop-down can edit. It defaults to false, and turning it on or off does not assign `Value` or `ValueNullable`.

This is not `KryptonDateRangePicker.ShowTime`. That property rewrites the stored range. This one does not.

## Packages

- `Krypton.Toolkit` owns the control, the closed-text pattern, and the drop-down time row.
- `Krypton.Ribbon` forwards `ShowTime` on `KryptonRibbonGroupDateTimePicker`.
- `Krypton.Toolkit.Utilities` forwards `ShowTime` on `KryptonDateTimePickerToolStripItem` and `DateTimePickerHostValues`.
- The grid column and cell live in `Krypton.Toolkit` (`KryptonDataGridViewDateTimePickerColumn` / `Cell`).

## Public API

```csharp
[Category("Behavior")]
[DefaultValue(false)]
public bool ShowTime { get; set; }
```

No new events. Date and time edits go through the existing `Value` setter, which raises `ValueChanged` and `ValueNullableChanged` once. The designer action list exposes the property. `[DefaultValue(false)]` is the serialization signal, the same as `ShowUpDown`.

`Format` and `CustomFormat` keep their meaning. The control does not rewrite them when `ShowTime` changes.

## Display

`ViewDrawDateTimeText` paints `EffectiveFormatPattern()`:

| `ShowTime` | `Format` | Pattern |
| ---------- | -------- | ------- |
| false | any | The pattern that property already used. |
| true | `Time` | `LongTimePattern`. Time is not appended twice. |
| true | `Custom` that already contains an unquoted `h`, `H`, `m`, `s`, `t`, `f`, or `F` | `CustomFormat`, unchanged. |
| true | otherwise | The date pattern, a space, then `CultureInfo.CurrentCulture.DateTimeFormat.ShortTimePattern`. |

`ShortTimePattern` is the culture's hours-and-minutes pattern. Seconds and milliseconds stay in `Value` and are shown only when the active pattern already contains `s` or `f` / `F`.

Because the closed text then contains time fields, Left/Right, Up/Down, digits, and A/P edit the time. That includes `ShowUpDown`, which has no drop-down.

## Drop-down

The drop-down is still one `KryptonContextMenu`. When `ShowTime` is false the menu is only the month calendar, and `AutoClose` is unchanged.

When `ShowTime` is true the menu adds a "Time" heading and an internal `KryptonContextMenuTimePicker` after the calendar. The item is created when the menu opens and disposed when the menu closes. Nothing is allocated while `ShowTime` is false.

The hosted editor is a `KryptonDateTimePicker`, not a `System.Windows.Forms.DateTimePicker`:

- `ShowUpDown = true`, `ShowCheckBox = false`, `ShowTime = false`.
- `Format = Custom`. The custom format is the time portion only: `LongTimePattern` when the owner format is `Time` or the effective pattern shows seconds, the owner's custom format when that format is time-only, otherwise `ShortTimePattern`.
- Seeded from the owner `Value` after the menu sets `Checked = true`.
- `MinDate` and `MaxDate` are the owner's full limits, not `.Date`.
- `AccessibleName` is "Time".

`AutoClose` is false on the calendar while the time row is showing, so a day click or Enter on the calendar does not dismiss the menu. Enter on the time editor closes the menu. Escape and a click outside close the menu and do not roll `Value` back. There is no OK or Cancel button and no draft value. Both the calendar and the time editor write straight to `Value`.

## Value rules

`DateTimePickerTime` combines the parts:

- A date edit takes year, month, and day from the calendar and hour, minute, second, and millisecond from the current `Value`.
- A time edit takes hour and minute from the editor. It takes the second only when the time pattern contains `s`. It always keeps the existing millisecond.
- When `ShowTime` is true, the combined value keeps `DateTimeKind`. When `ShowTime` is false, the calendar path still uses the constructor that produces `DateTimeKind.Unspecified`.
- If the combined value is outside `MinDate` / `MaxDate`, the limit is assigned. The `Value` setter itself does not clamp.
- Pushing the owner value back into the open editor does not raise a second pair of change events.
- Toggling `ShowTime` while the value is `DBNull` does not assign a `DateTime`.

While the menu is open, changing `MinDate` or `MaxDate` still clamps `Value` and also pushes the new limits into the calendar (date only) and the live time editor (full `DateTime`).

## Hosts

The grid cell, grid column, ribbon group, and tool-strip host copy `ShowTime` the same way they copy `ShowUpDown`. Grid display text uses the same effective pattern. `DateTimePickerHostValues.IsDefault` is true only when `ShowTime` is false along with the other factory defaults.
