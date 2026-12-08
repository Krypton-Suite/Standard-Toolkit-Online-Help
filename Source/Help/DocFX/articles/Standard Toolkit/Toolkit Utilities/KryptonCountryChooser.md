# Krypton Country Chooser

Issue [#4726](https://github.com/Krypton-Suite/Standard-Toolkit/issues/4726). The controls live in `Krypton.Toolkit.Utilities` and ship in the `Krypton.Standard.Toolkit` package. Country data does not depend on a control.

## Architecture

`CountryInfo` and `CountryRepository` are the catalog. `KryptonCountryChooser` is a `KryptonComboBoxUserControl`: the closed editor is read-only, and search runs inside the drop-down. `KryptonWorldMap` is a separate control. The two stay in sync through the ISO alpha-2 code. A reentrancy flag stops the map and the chooser from echoing the same change.

The chooser does not require the map. The map does not keep a second country database. It asks `CountryRepository` for the display name.

## Catalog

The built-in rows are generated from Unicode CLDR 49 (Unicode License v3) plus libphonenumber calling codes (Apache 2.0). Regeneration is `Scripts/Data/Build-CountryCatalog.ps1` and `Scripts/Data/GenerateCountryData`. It is not part of the product build. `CountryData.g.cs` is the committed result. Notices sit beside the data.

Each `CountryInfo` stores the English name, official name (the CLDR name when no separate form exists), alternative names, alpha-2, alpha-3, a three-digit numeric code, region, subregion, currency code and English currency name, calling code digits, largest city, population, and `CountryKind`.

Alpha-2 is the key. Names are not keys. Numeric codes stay three characters (`"036"`). `CountryKind.DependentTerritory` is used when CLDR containment parents the code under another alpha-2 territory. CLDR 49 does not do that for this extract, so the built-in rows are `Assigned`. User-assigned codes (`AA`, `ZZ`, `QO`, `QU`, `QM`–`QZ`, `XA`–`XZ`, including `XK`) are omitted.

There is no capital field. `LargestCity` is the Natural Earth 10m place with the highest `POP_MAX`, and `Population` is that extract's 2017 `POP_EST`. Both are empty or null when the place is missing from Natural Earth.

```csharp
CountryInfo? unitedKingdom = CountryRepository.GetByAlpha2Code("GB");
CountryInfo? australia = CountryRepository.GetByNumericCode("36");
IReadOnlyList<CountryInfo> matches = CountryRepository.SearchCountries("cote");
```

`GetByAlpha2`, `GetByAlpha3`, and `GetByNumeric` throw when the text is null, blank, or the wrong shape, and return null when the code is well formed but absent. `"36"` and `"036"` find the same row.

`CountryRepository.Create` checks a custom list: null entries, blank required codes, bad shapes, and duplicate alpha-2, alpha-3, or numeric values throw through `ThrowHelper`. Assign that instance to `KryptonCountryChooser.Values.Repository`. There is no second `Countries` or `DataSource` property.

## Search

Search is case-insensitive and diacritic-insensitive for the English catalog culture. Punctuation is stripped, so `cote` matches `Côte d’Ivoire`. The haystack also includes the official name, alternative names, alpha-2, alpha-3, numeric code (with and without leading zeroes), calling code, region, subregion, and currency. Null or whitespace returns the full list, sorted by display name. The haystack is built once per repository.

## Chooser

Chooser settings live on `Values` (`KryptonCountryChooserValues`), an expandable object in the property grid. `Values.SelectedCountry` is the source of truth. `Values.SelectedCountryCode` gets and sets alpha-2. Empty clears the selection when `Values.AllowNullSelection` is true (the default). `SelectedCountryChanged` fires once per real change, including clear. Setting the same country again does not fire.

`Values.IncludedCountryCodes` limits the list when it is not empty. `Values.ExcludedCountryCodes` always wins. A filter change that drops the current country clears it and raises `SelectedCountryChanged`, even when null selection is otherwise off, because that country is no longer available.

Closed text is the name, the code, or both, from `Values.ShowCountryNames` and `Values.ShowCountryCodes`. At least the name is shown when both are off. `Values.PlaceholderText` defaults to `Select a country` and is recorded as the designer cue, so a fresh drop is not Modified. Strings live on `Values.Strings`. Country names stay in the catalog.

`Values.ShowFlags` draws a flag from the shared sprite. `Values.ShowToolTips` shows a details line in the drop-down (region, currency, calling code, alpha-3, numeric) and the same text as a tooltip. Empty fields are omitted. The details line is visible without hovering.

`Values.ShowSearchBox`, `Values.ShowClearButton`, `Values.MaxVisibleItems`, `Values.AutoCloseOnSelection`, and the inherited `DropDownWidth`, `DropDownHeight`, and `DropDownResizable` control the popup. `AutoOpenOnType` stays false so a query with no matches does not close the popup.

Keyboard when closed: Enter or Down opens. F4 and Alt+Down are the base combo keys. When open: Up, Down, Home, End, Page Up, and Page Down move the list; Enter commits; Escape closes without changing the committed country; Ctrl+Backspace clears the search; Ctrl+Delete clears the selection when null is allowed. Focus returns to the editor on close.

The accessible role is combo box. The name is “Country”. The value is the selected display name, never the flag alone. List rows expose the country name.

The designer smart tag edits the placeholder, flags, ISO codes, map visibility, political colours, and zoom. The constructor does not download anything and does not parse the map while the control is in design mode.

## Flags

Flags are not part of `CountryInfo`. They come from lipis/flag-icons 7.5.0 (MIT), rasterized ahead of time into `CountryFlags.png` plus an index. Runtime code does not reference `Krypton.Drawing`, does not ship SVGs, and does not download. A missing frame leaves an empty slot. Callers must not dispose the shared images. The MIT notice is `Resources/NOTICE.txt` and `Resources/FlagIcons-LICENSE.txt`. National-flag use laws are outside that licence.

`Scripts/Data/GenerateCountryAssets` rebuilds the sprite with the toolkit’s Direct2D SVG rasterizer. It is not part of the build.

## World map

`KryptonWorldMap` draws Natural Earth 110m Admin-0 countries (public domain). The committed file is `WorldMap.bin` (`KWM1`): quantized int16 longitude and latitude, then one `MAPCOLOR7` byte per feature (`0` when the source has none). `ISO_A2` is used when it is a real alpha-2. This extract has no `ISO_A2_EH`; France is recovered from `WB_A2`, and Norway from `ADM0_A3` via the CLDR alpha-3 map. Features that still have no ISO code (Northern Cyprus, Somaliland) are drawn and cannot be selected. The citation is `Mapping/NOTICE.txt`.

The projection is equirectangular. A longitude jump of more than 180° splits a ring, except the Antarctic seam from `(180, -90)` to `(-180, -90)`, which stays in the ring so the fill runs along the bottom of the map instead of a chord across the ocean. Hit testing rejects by bounding box, then uses an even-odd test. One bitmap is cached for the current size, palette, colour mode, zoom window, and selection. Hover and the zoom buttons are painted on top of that bitmap. The hover tip is a `KryptonToolTip` placed at the pointer: the flag is the image, the country name is the heading, and the body is `CountryInfo.FormatTooltipContent` (largest city, Natural Earth 2017 population, and currency). Missing facts are omitted. `KryptonWorldMap.Values.ShowTooltip` hides it. The chooser's flag and clear buttons keep their button-spec tooltips. The first load can parse off the UI thread. Paint before that shows an empty palette panel. The control does not geolocate the user. Outlines are de facto Natural Earth boundaries, not a sovereignty statement.

`KryptonCountryChooser.Values.ShowWorldMap` defaults to false. `MapPlacement` is `Left`, `Right`, `Above`, or `Below` the list (default `Right`). `MapWidth` and `MapHeight` size that pane. The map’s own highlight, colours, and zoom live on `KryptonWorldMap.Values`, not on the control. `KryptonWorldMap.Values.ColorCountries`, and `KryptonCountryChooser.Values.MapColorCountries`, fill each country from Natural Earth `MAPCOLOR7` so neighbours differ. Both default to false, which keeps the single palette fill. The selected country still uses the palette highlight. `KryptonWorldMap.Values.ShowSatellite`, and `MapShowSatellite` on the chooser, default to false. Turn either on to draw the embedded NASA Blue Marble image (public domain, 2048 by 1024, equirectangular). It replaces the flat fills. Borders stay on top, and hover and selection are translucent so the image remains visible. Zoom uses the same window, so the image pans with the outlines. `KryptonWorldMap.Values.AllowZoom`, and `MapAllowZoom` on the chooser, default to false. Turn either on for + / − / 1 buttons, wheel zoom toward the pointer, and drag to pan. The `+` and `−` keys zoom while the pointer is over the map, or while the map has focus. Arrow keys pan once the view is zoomed in, and a double-click frames the country under the pointer (nearby land when the country spans distant territories). `0` returns to the whole world when the map has focus. `ZoomIn`, `ZoomOut`, and `ResetZoom` stay on the map. The drop-down search box and country list keep `+`, `−`, and the arrow keys. `KryptonWorldMap.Values.Zoom` is 1 for the whole world and clamps to 16. Hit testing uses the same window as the drawing. The map control can also be dropped on a form by itself. `KryptonWorldMap.Values.SelectedCountryCode` stays in sync with `KryptonCountryChooser.Values.SelectedCountryCode`.

## Validation

- NUnit: `Source/Unit Tests/Utilities/Krypton.Toolkit.Utilities.Tests` (`net10.0-windows`). Covers lookup, search, custom-catalog validation, include/exclude, selection events, map load, France, United Kingdom, and Antarctica hit tests, an ocean miss, a missing resource, zoom clamping, and map dispose.
- TestForm: `KryptonUtilities/Feature/KryptonCountryChooserDemo`, registered from `StartScreen`.
- Screenshots: `Scripts/UnitTests/Invoke-CountryChooserScreenshot.ps1`.
- Designer defaults: `Scripts/UnitTests/UnitTest-DesignerSerializationDefaults.ps1`.

## Limitations

- Display names are CLDR English. Other languages are a custom `CountryRepository`.
- No capital city. The tooltip names the largest Natural Earth place instead.
- No per-character highlight inside a list row. `KryptonListBox` draws one short-text run.
- The map is 110m and omits features with no ISO alpha-2.
- Emoji flags are not used.
- This repository has no DocFX project, so the public contract is the XML docs on the types above.
