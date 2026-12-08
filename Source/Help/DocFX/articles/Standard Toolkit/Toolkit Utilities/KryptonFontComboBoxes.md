# Font combo boxes

`KryptonFontComboBox` (`Krypton.Toolkit.Utilities`) and `KryptonFontRibbonComboBox` (`Krypton.Ribbon`) select a font family. The catalog, recent list, and favourite list live in `Krypton.Toolkit` so the ribbon does not reference Utilities. Style is a separate control: `KryptonFontStyleComboBox` and `KryptonFontStyleRibbonComboBox`.

## Architecture

`KryptonFontSelectionSource` is a UI-free object, not a component. Each family control creates one and disposes it. Assign the same instance to `FontSource` on both family controls, and to the style controls when they should hide styles that face cannot draw. A source the control did not create is not disposed by that control.

Installed names are read on the first query from `InstalledFontCollection`. Only the names are kept. The collection is disposed before the query returns. `IncludeFontFamily` keeps the caller-supplied `FontFamily` so `CreateFont` can build a face from a private collection. The source never disposes that instance and never installs the font. `IncludeFontFile` loads a file into one `PrivateFontCollection` the source owns. `SetFontNames` and `Dispose` dispose that collection. Caller-supplied families stay in the custom list until `SetFontNames` drops them, and they are not disposed.

Recent names are a most-recently-used list, capped by `MaxRecentFonts` (default 8). Favourites are a separate distinct list, in the order they were added. `SaveLists` and `LoadLists` write those two lists. The catalog itself is not stored. See **List file**.

`KryptonFontSelectionStrings` is a `GlobalId` on the source (`Cue`, `RecentHeading`, `FavouritesHeading`, `NoFonts`, `NoMatches`, `AccessibleName`, `AccessibleDescription`). English defaults. `IsDefault` is true until a string changes. These strings are not on `KryptonManager.Strings`. Both family controls expose the same instance as `Strings`.

List rows that implement the internal preview contract are painted by `KryptonComboBox`. The palette still supplies the row background and the disabled, tracking, and normal colours. A heading row is not a selection. When preview is off, or the face cannot be created, the row uses the palette content font. The preview cache holds a bounded set of faces and disposes them when the preview size changes or the owner is disposed. Callers must not dispose a cache font.

`KryptonRadialMenuFontListItem` copies `FontNames` in its constructor, so the ring is the full installed catalog. The ring still scrolls. The radial menu's own visible-item cap is unchanged.

## Public API

Shared source (`Krypton.Toolkit`):

| Member | Behavior |
| --- | --- |
| `FontNames` | Sorted installed names plus included families. First read enumerates. |
| `RecentFontNames` | Newest first. A copy of the recent list. |
| `FavouriteFontNames` | Addition order. A copy of the favourite list. |
| `Filter` | Case-insensitive `IndexOf` over family names. Empty or whitespace returns the full list. |
| `TryResolveFamilyName` | Canonical name, or false. Does not throw for an unknown name. |
| `SetFontNames` | Replaces the installed catalog. Disposes the file-loaded collection, drops included families without disposing caller-owned instances, and prunes recent and favourite names that are no longer known. |
| `IncludeFontFamily` | Records a caller-owned `FontFamily`. The caller disposes it. |
| `IncludeFontFile` | Appends families from a font file into the source-owned private collection and records each one. Returns how many families that call appended. Zero when the file is not a usable font. A missing or empty path throws `ArgumentException`. The font is not installed for Windows. |
| `Remember` | Moves a known name to the front of the recent list. Returns false when that name is already first. |
| `AddFavourite` / `RemoveFavourite` | Distinct favourite names. Unknown names are ignored. |
| `MaxRecentFonts` | At least 1. Default 8. |
| `CreateFont` | Tries the requested style, then `FontStyle.Regular`. Returns null when the size is not usable or the face cannot be created. The caller disposes the `Font`. |
| `IsStyleAvailable` | True when the family can draw that style. An unknown name is false. |
| `SaveLists` / `LoadLists` | Recent names and favourite names only. See **List file**. |
| `Changed` | Catalog, recent list, or favourite list changed. |
| `Strings` | List captions. `IsDefault` until a caption changes. |
| `Dispose` | Disposes the file-loaded collection. Does not dispose caller-supplied families. |

Family controls (`KryptonFontComboBox`, `KryptonFontRibbonComboBox`):

| Member | Default | Behavior |
| --- | --- | --- |
| `FontSource` | Owned source | Null restores the owned source. |
| `SelectedFontFamilyName` | `""` | Unknown names are kept and do not throw. |
| `SelectedFontStyle` | `Regular` | Used by `CreateSelectedFont`. Does not change the family. |
| `SelectedFontSize` | `12` | Point size for `CreateSelectedFont`. Must be greater than zero. |
| `ShowFontPreview` | `true` | Draws the family name in that face. The accessible text stays the name. |
| `PreviewFontSize` | `12` | List preview only. |
| `FilterEnabled` | `true` | Typing filters. When false, the standalone control jumps to a prefix. |
| `ShowRecentFonts` | `true` | Pins recent names under a heading. |
| `ShowFavouriteFonts` | `false` | Pins favourites under a heading. |
| `MaxRecentFonts` | `8` | Writes through to `FontSource`. |
| `AddFavourite` / `RemoveFavourite` | | Writes through to `FontSource`. |
| `CreateSelectedFont` | | New `Font` for the current family, style, and size, or null. |
| `ListsPath` | `""` | Empty does not read or write. A path that does not exist yet is kept and written on the next list change. An existing file is loaded and is not rewritten by that load. |
| `Strings` | Source strings | Same object as `FontSource.Strings`. |
| `SelectedFontFamilyChanged` | | Family, style, or output size changed. Default event. |

The standalone control also raises the base drop-down events (`ValueCommitted`, `DropDownOpening`, `DropDownOpened`, `DropDownClosed`). The ribbon item raises `DropDown`, `DropDownClosed`, `SelectionChangeCommitted`, and `SelectedIndexChanged`.

There is no `SelectedFont` property. Families that lack a style still fall back inside `CreateFont`.

When two controls share one source, set `ListsPath` on one of them. Both would write the same file on `Changed`.

### Style controls

`KryptonFontStyleChoices` (`Krypton.Toolkit`) is the fixed list: Regular, Bold, Italic, Bold Italic, Underline, Strikeout. `IndexOf` matches the value exactly. A combination that is not in the list returns -1. `StyleAt` and `TextAt` throw `ArgumentOutOfRangeException` for an index outside that list.

`KryptonFontStyleComboBox` (`Krypton.Toolkit.Utilities`) and `KryptonFontStyleRibbonComboBox` (`Krypton.Ribbon`) are drop-down lists. They do not change the selected family.

| Member | Default | Behavior |
| --- | --- | --- |
| `SelectedFontStyle` | `Regular` | A value that is not one of the six choices becomes Regular. |
| `FontFamilyName` | `""` | Empty lists every choice. A non-empty name hides styles `IsStyleAvailable` rejects. |
| `FontSource` | null | Null probes `FontFamily` directly. The control does not dispose the source. |
| `SelectedFontStyleChanged` | | The selected style changed. Default event. |
| `Items` | | Hidden. The control fills the list. |

If the current style is not offered, the selection moves to the first style that is. When the family cannot be created, only Regular is offered. `CreateFont` on the family control can still fall back when the style picker and the family control disagree.

The ribbon style item defaults to a width of 120 (`MinimumSize` and `MaximumSize`). Add it to a triple, lines, or stack the same way as `KryptonRibbonGroupComboBox`.

## List file

`SaveLists` writes UTF-8 without a BOM. The first line is `krypton-font-lists 1`. A `recent` line starts the recent section. A `favourites` line starts the favourite section. Each following line is one family name. Index 0 of the recent section is the newest name. Blank lines are ignored. Names that appear before either section are ignored.

```text
krypton-font-lists 1
recent
Arial
Georgia
favourites
Consolas
```

The stream overloads leave the stream open. `SaveLists(string)` creates parent folders and replaces the file. `LoadLists(string)` reads the whole file, closes it, then applies the lists, so a `Changed` subscriber can write the same path. A missing file throws `ArgumentException`. A header other than `krypton-font-lists 1` throws `ArgumentException`. Names that are not in the catalog are dropped. Duplicate names are dropped. The recent list is trimmed to `MaxRecentFonts`.

`LoadLists` raises `Changed`. `ListsPath` suppresses its own write for that load.

## Usage

```csharp
var fonts = new KryptonFontSelectionSource();
fontCombo.FontSource = fonts;
ribbonFontCombo.FontSource = fonts;
styleCombo.FontSource = fonts;
fontCombo.ListsPath = listsFile;

fontCombo.SelectedFontFamilyName = "Segoe UI";
styleCombo.FontFamilyName = fontCombo.SelectedFontFamilyName;
styleCombo.SelectedFontStyle = FontStyle.Bold;
fontCombo.SelectedFontStyle = styleCombo.SelectedFontStyle;
fontCombo.SelectedFontSize = 14f;

using Font? face = fontCombo.CreateSelectedFont();
```

`KryptonFontRibbonComboBox` is a ribbon group item. Add it to a triple, lines, or stack the same way as `KryptonRibbonGroupComboBox`. Its default width is 180. The drop-down is the hosted combo box, so ribbon focus and key tips stay on the existing combo path. Enter commits the highlighted family. Escape closes the list and restores the committed name. Left, Right, and Tab stay with the ribbon.

The standalone control uses the Utilities drop-down. The editor keeps focus while the list filters.

## Designer

`KryptonFontComboBox` is a toolbox control. The designer subclasses `KryptonComboBoxUserControlDesigner`. A fresh drop does not enumerate fonts. `Strings` stays at `IsDefault` until a caption is edited.

`KryptonFontStyleComboBox` is a toolbox control. It uses `KryptonComboBoxDesigner`. `DropDownStyle` is `DropDownList`. `Items` is hidden.

`KryptonFontRibbonComboBox` and `KryptonFontStyleRibbonComboBox` are `[ToolboxItem(false)]`. The triple, lines, and stack collection editors offer both next to the standard ribbon combo. `Items` is hidden. The family list is rebuilt from the source. The style list is rebuilt from `KryptonFontStyleChoices`.

## Edge cases

- Enumeration failure yields an empty catalog. The controls show the empty-catalog string.
- An unknown `SelectedFontFamilyName` is kept. `CreateSelectedFont` returns null.
- `IncludeFontFamily` after the catalog has already been read still merges that name.
- `SetFontNames` disposes file-loaded families and drops caller-supplied families without disposing them, then prunes recent and favourite names that are no longer in the catalog.
- `LoadLists` drops a name that is not in the catalog. A missing file or a file without the version line throws.
- `IncludeFontFile` returns zero when the file cannot be added. A missing path throws.
- An empty `FontFamilyName` on a style control lists every choice. A family that cannot be created offers Regular only.
- `KryptonFontComboBox` and `KryptonFontStyleComboBox` are covered by `FontComboDirectionTests`. That pass is not a claim that chrome is mirrored. The ribbon items are components, so they are NotApplicable in the direction matrix.
