# Theme collection editor

## Overview

`KryptonThemeCollectionEditor` in `Krypton.Toolkit.Utilities` is the toolbox component. It owns one modeless window, or a separate modal dialog, and edits a `.ktheme` collection. A version 2 directory archive and a kind-2 collection share the same window. The component picks the file API from `IsDirectoryArchive`.

The visual form, `VisualKryptonThemeCollectionEditorForm`, is `internal` and `[ToolboxItem(false)]`. Hosts construct the component. They do not construct the form.

`KryptonPaletteCollectionEditor` remains the older kind-2 add/remove dialog. Do not replace it with this window.

| Piece | Where |
| --- | --- |
| Component and file operations | `Components/Krypton Theme Collection Editor/Controls Toolkit/KryptonThemeCollectionEditor.cs` |
| Window | `Controls Visuals/VisualKryptonThemeCollectionEditorForm.cs` |
| Localisable text | `Translations/KryptonThemeCollectionEditorStrings.cs` |
| Events | `EventArgs/KryptonThemeCollectionEditorEventArgs.cs` |
| Shared file API | `KryptonPaletteFile` in `Krypton.Toolkit` |

The component is `[ToolboxItem(true)]`, `[DefaultProperty(nameof(CollectionPath))]`, and uses the `KryptonListBox` toolbox bitmap. A fresh drop has an empty `CollectionPath` and default `Strings`, so the property grid stays unmodified. `CollectionName`, `SelectedItem`, `Items`, and `IsDisposed` are `[Browsable(false)]` and hidden from designer serialization.

## Showing the window

`Show()` and `Show(IWin32Window?)` are modeless. They reuse one window, call `ShowCollection` with the current path, and bring it forward. `ShowCollection` updates the path and an open window. It does not create the window.

`ShowDialog()` and `ShowDialog(IWin32Window?)` use a second form. That dialog is disposed when it closes. It does not replace the modeless window and it does not raise `Closed`. The path the user browsed to is copied back onto the component.

`Closed` fires when the modeless window closes. Disposing the component closes that window. `FormClosed` clears the component's form reference before `Closed` runs, so a `Closed` handler that disposes the component does not close the form a second time.

The static helpers match the palette collection editor:

- `Show(owner, path)` creates a component, hooks `Closed` to `Dispose`, and shows it modeless.
- `ShowDialog(owner, path)` creates a component, shows it modally, and disposes it.

`IsDisposed` is a public flag the component sets itself. `Component` on `net472` does not expose `IsDisposed`, so hosts cannot use the base property.

## Properties

| Property | Behaviour |
| --- | --- |
| `CollectionPath` | Path shown when the editor opens. May be empty so the user can browse or create a file. Setting it updates an open window |
| `CollectionName` | Display name. When the window is closed, the getter reads `GetCollectionName`, or the file name without an extension when that is empty. The setter writes `SetDirectoryArchiveName` or `SetCollectionName` and reloads an open window. A missing file, or a file that is neither an archive nor a kind-2 collection, only updates the open text and does not throw |
| `SelectedItem` | Selected theme name or stored relative path. Null when the window is closed or nothing is selected |
| `Items` | Theme names or stored paths in list order. Empty when the window is closed |
| `Strings` | `KryptonThemeCollectionEditorStrings`. `ShouldSerializeStrings` is true when `IsDefault` is false. `ResetStrings` restores the English defaults |

## Editing

These methods call the same `KryptonPaletteFile` operations as the buttons. An open window reloads afterwards. `AddFile`, `Remove`, `Extract`, and `Reorder` throw when `CollectionPath` is empty (`Strings.ChooseCollectionFirst`).

| Method | Archive | Kind-2 collection |
| --- | --- | --- |
| `AddFile(sourcePath)` | `AddToDirectoryArchive` with the source file name | `AddToCollection` |
| `Remove(key)` | `RemoveFromDirectoryArchive`. `key` is the stored path, including the extension | `RemoveFromCollection`. `key` is the theme name |
| `Extract(destinationDirectory)` | `ExportCollectionToDirectory` (original files) | `ExportCollectionToDirectory` (each theme as `.kthemex`) |
| `Reorder(keys)` | `ReorderDirectoryArchive`. Bytes stay | `ReorderCollection`. Themes are re-serialized |
| `Refresh()` | Reloads an open window. Does nothing when the window is closed | Same |

`AddFile` returns false when the user declines a duplicate. A duplicate archive path or palette name prompts with `KryptonMessageBox` Yes/No, using the open window as the owner when there is one. Accepting the prompt calls the same API with `replaceExisting: true`. Any other exception propagates. The window's Add button catches that exception and shows it. The component method does not.

`Remove` raises `ThemeRemoved` on the component after the file changes. The window's Remove button raises the form event instead, and the component forwards it. One gesture does not raise the component event twice. The last archive file and the last kind-2 theme still cannot be removed. The existing API message is shown. Delete the file to remove the last item.

`Extract` returns the destination directory. It does not change the collection.

## Events

`ThemeEditRequested` uses `KryptonThemeCollectionEditEventArgs`. `CollectionPath` is the file. `ThemeName` is the theme the host should open. For an archive that is the theme inside the stored file, not the stored path. The host sets `Cancel` when it does not open the theme. The collection is left unchanged.

A stored archive file that contains several themes (`TryResolveDirectoryArchiveTheme` with `wholeFile` false) is chosen inside the editor before the event is raised. The host then opens that one theme. Nested pack themes are not saved back in place.

`ThemeRemoved` uses `KryptonThemeCollectionRemovedEventArgs`. `ThemeName` is the theme name, or the stored relative path for an archive.

## Drag, drop, and view

The list accepts file drops anywhere on the window. A dropped palette file is added with `AddFile`.

Dragging a row onto another row reorders. The internal format is `Krypton.ThemeCollectionReorder`. That format is checked before `FileDrop`, so an internal drop does not add the temporary export back into the collection.

Dragging a row out copies the file. An archive uses `ExportDirectoryArchiveFile`, so the original bytes and relative folders are what Explorer receives. A kind-2 theme is exported as a single palette file. `DoDragDrop` offers Copy and Move. Explorer Copy leaves the collection unchanged. Shift+drag is the Windows Move convention: the copy lands, then the item is removed. A drop back on the list sets an internal flag so that Move reorders instead of removing.

If the remove fails because it is the last item, Explorer already has the copy. The window shows the API message plus `Strings.DragCopiedButStayed`.

The view combo is session-only: Details, Large icons, Small icons, List, Tiles. It is not written to the file.

## Strings

`KryptonThemeCollectionEditorStrings` is a `GlobalId`. `Reset` restores every property from the constructor. `IsDefault` compares each property with that default. `ToString` is empty when `IsDefault` is true and `Modified` otherwise, which is what the property grid reads.

The form reads these strings for the window title, labels, buttons, view names, column headers, status lines, and dialogs. `ThemeContainerDialogFilter` is `ThemeContainerFilter` plus `AllFilesFilter` and is not browsable. `CollectionFileStem` defaults to `Themes`. The window appends `.ktheme` when it creates a file.

## Hosts

Palette Designer (`Theme-Palettes`, `MainForm`) keeps one `KryptonThemeCollectionEditor`. The manage command creates it when the field is null or `IsDisposed`, wires `ThemeEditRequested`, `ThemeRemoved`, and `Closed`, then calls `ShowCollection` and `Show(this)`. `Closed` copies `CollectionPath`, clears the field, and notes a missing theme. `ThemeEditRequested` confirms a discard or save and opens the theme. `ThemeRemoved` tells the designer whether an archive file or a kind-2 theme left the open document. Restart Palette Designer after a toolkit build. A running process keeps the previous binary.

TestForm `ThemeCollectionEditorDemo` (`KryptonUtilities\Feature`, StartScreen "Theme collection editor") builds a two-file version 2 archive under the temp directory (`Office\Lime.xml` and `Orange.xml`, collection name "Sample archive") and opens it through the component. An existing sample file is deleted first.

Standard-Toolkit-Demos was left unchanged for this feature. The clone was on another branch with unrelated edits.

## Edge cases

- `ShowDialog` must not dispose the modeless window. It builds a form with `modeless: false` and does not store it.
- Setting `CollectionName` on a single-theme file does not call `SetCollectionName`. That API requires a kind-2 collection.
- `Reorder` on an archive must list every stored path once, including extensions. `ReorderCollection` on an archive throws and tells the caller to use `ReorderDirectoryArchive`.
- Thumbnails from `GetThemeThumbnails` are caller-owned. Do not dispose both the returned image and `palette.Thumbnail`.
- The `.resx` for the visual form uses `ManifestResourceName` and `LogicalName` `Krypton.Toolkit.Utilities.%(Filename)` so the generated path stays under 260 characters.
