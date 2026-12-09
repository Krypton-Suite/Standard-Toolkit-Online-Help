# KPLT container version

## Overview

A `.ktheme` file is a little-endian `KPLT` container. The `uint16` after the magic is the container version. That number is not the palette schema and not the thumbnail catalog.

Single-theme files and kind-2 collections are written as container version 1. A folder packed into one `.ktheme` is a directory archive and is written as container version 2. Readers accept 1 and 2. A version 1 reader cannot parse an archive.

Owners:

| Piece | Where |
| --- | --- |
| Writer constants | `SharedStaticConstants.DEFAULT_THEME_PALETTE_CONTAINER_VERSION` (1) and `DIRECTORY_ARCHIVE_CONTAINER_VERSION` (2) |
| Public constants | `KryptonPaletteFile.ContainerVersion`, `DirectoryArchiveVersion`, `ContainerMagic` (`KPLT`) |
| Read and write | `KryptonPaletteBinaryPersistence` (`ReadVersionedHeader`, `WriteDirectoryArchive`) |
| File API | `KryptonPaletteFile` partials `KryptonPaletteFile.Container.cs`, `KryptonPaletteFile.Directory.cs`, `KryptonPaletteFile.Collection.cs`, `KryptonPaletteFileFormat.cs` |
| In-memory import | `KryptonCustomPaletteBase.ImportWithUpgrade` |

## Three version numbers

| Version | Where it lives | Current value | What a bump means |
| --- | --- | --- | --- |
| Container | `uint16` immediately after the `KPLT` magic | Single-theme and kind-2: `ContainerVersion` (1). Directory archives: `DirectoryArchiveVersion` (2) | A layout version 1 readers cannot parse. Archives are already version 2. Do not raise the version 1 writer constant for them |
| Palette schema | `int32` in a version 1 header, and the `Version` attribute on `KryptonPalette` XML | `SharedStaticConstants.CURRENT_SUPPORTED_PALETTE_VERSION` (23) | Palette property persistence changed. XML and compressed-XML containers are raised by `ImportWithUpgrade`. Native payloads are not |
| Thumbnail catalog | `uint16` after the trailing `KPTH` magic on a kind-2 collection | `ThumbnailCatalogVersion` (1), magic `KryptonPaletteFile.ThumbnailCatalogMagic` | The catalog payload changed. Older readers ignore bytes past the collection entries, so this does not bump the container version |

## Layout

Magic is four ASCII bytes `KPLT`, then the container version. The remainder depends on that version. `ReadVersionedHeader` is the switch a later bump extends. Keep the version 1 and version 2 cases.

### Version 1

Payload kind (`uint16`), palette schema (`int32`), name length (`uint16`) plus UTF-8 name, then the payload.

| Kind | Constant | Payload |
| --- | --- | --- |
| 0 | `KindCompressedXml` | Deflate of the palette XML |
| 1 | `KindNative` | Native persist records |
| 2 | `KindCollection` | Named theme collection |

Kind 2 is `uint16` count, then that many entries of name length plus UTF-8 name, inner kind (`uint16`), payload length (`int32`), and payload bytes. An optional catalog may follow: ASCII `KPTH`, catalog version (`uint16`), byte length (`int32`), then that many bytes (`uint16` count, then per image name, width, height, and PNG). `GetThemeThumbnails` returns those images. The caller disposes the non-null ones. Do not also dispose `palette.Thumbnail` when it is the same instance.

### Version 2

Version 2 is only the directory archive. Kind is `uint16` 3 (`KindDirectoryArchive`). There is no palette schema in this header.

After the kind: display-name length (`uint16`) plus UTF-8 name, file count (`uint32`), then each stored file as path length (`uint16`), UTF-8 relative path, byte length (`uint32`), and the original file bytes. Paths use `/` and keep the extension (`Office/Lime.xml`).

`UpgradeContainer` does not rewrite a version 2 file into kind 2, and it does not rewrite a version 1 file into version 2.

## Reading

`TryGetContainerVersion` returns true only for a KPLT file, including a version this toolkit cannot import. `.kthemex`, `.xml`, a folder, and JSON return false or throw. JSON is rejected as not a palette format. A missing file throws `FileNotFoundException`.

`EnsureSupportedContainerVersion` rejects version 0 with "is not supported" and a value above `DirectoryArchiveVersion` with "newer than this toolkit (2)". Version 1 stays the single-theme and kind-2 reader.

`GetThemeNames` on a file returns the names in file order. A single-theme file yields one name, which may be empty. On a folder it returns the same relative `/` names the directory walk uses (`Office Themes/2013/Access 2013`). A nested `.ktheme` inside a folder is flattened to those theme names on import. The archive still stores that file whole.

`IsCollection` is true for a kind-2 file, and for a folder whose walk has more than one theme. A single-theme `.ktheme`, `.kthemex`, XML file, or a folder with one palette file is not a collection.

`GetCollectionName` reads the kind-2 or archive header. A multi-theme folder returns the folder name. A single-theme file or folder returns empty.

`IsDirectoryArchive` is true only when the file exists and its container version is 2. A missing path or a folder returns false.

## Upgrade

`UpgradeContainer` re-saves a KPLT `.ktheme` that is older than `ContainerVersion`. A file already at version 1, and a version 2 archive, are returned unchanged. Version 0 throws. A version above 2 throws. `.kthemex` and `.xml` throw because they are not KPLT containers.

The rewrite keeps the payload kind of a single theme. A kind-2 file keeps the collection name, theme names, and thumbnail catalog. Compressed XML still follows `ImportWithUpgrade` for the schema. A native payload is not schema-upgraded.

`ImportWithUpgrade` loads an older supported container in memory and does not replace the file. Call `UpgradeContainer` when the file itself should move forward. A version 2 stream is imported as an archive payload, not as one palette. There is no automatic container-version rewrite on import.

## Folders and archives

A folder of palette files is a package for `GetThemeNames`, `IsCollection`, `GetCollectionName`, `GetThemeThumbnails`, and `Import`. One walk in `KryptonPaletteFile.Directory.cs` feeds listing and import. `TryGetContainerVersion` and `UpgradeContainer` stay file-only. A directory on disk is not a KPLT container.

`ExportCollectionFromDirectory` writes a version 2 archive. It stores the original palette bytes and their relative `/` paths. It does not build a kind-2 theme list. `ignoreDefaults` is ignored because the bytes are not re-serialized. The destination must be `.ktheme`. An empty folder throws. The destination file is skipped when it sits inside the source folder, so an archive is not packed inside itself.

The two-argument overload searches subdirectories, does not ignore defaults, and uses the folder name as the display name. The five-argument overload takes `searchSubdirectories`, `ignoreDefaults`, and `collectionName`. There is no overload that takes only a collection name as a third argument.

`ExportCollectionToDirectory` copies an archive back: it recreates the relative folders, overwrites those paths, and leaves other files in the destination. A version 1 collection still re-saves each theme as `.kthemex`. A directory source is rejected.

`ExportDirectoryArchiveFile` writes one stored file under the destination and recreates its relative folders. The archive is not changed. A missing path throws "Archive file '{path}' was not found."

## Changing an archive

These methods require an existing version 2 file. They rewrite that file and leave the other stored files in place.

| Method | Effect |
| --- | --- |
| `AddToDirectoryArchive` | Copies one `.kthemex`, `.ktheme`, or `.xml` file. An empty relative path uses the source file name. A duplicate path throws "Duplicate archive path" unless `replaceExisting` is true |
| `RemoveFromDirectoryArchive` | Removes one stored path, including the extension. The last file throws "The last file in a directory archive cannot be removed." |
| `ReplaceDirectoryArchiveFile` | Replaces one stored file's bytes. The path and display name stay |
| `SetDirectoryArchiveName` | Changes the header name. Stored files stay |
| `ReorderDirectoryArchive` | Puts the stored files in the given order. Every path must appear once. Bytes and the display name stay |
| `GetDirectoryArchiveFiles` | Lists stored `/` paths, including extensions, in archive order |
| `TryResolveDirectoryArchiveTheme` | Maps a theme name from `GetThemeNames` to the stored path. `wholeFile` is true when that stored file contains only that theme |

`ReorderCollection` refuses an archive first ("File is a directory archive. Reorder its stored files with ReorderDirectoryArchive.") so an archive is never passed through `ExportCollection` and turned into kind 2. Kind-2 reorder re-serializes the themes. Archive reorder keeps the original bytes.

Kind-2 add, remove, and rename stay on `AddToCollection`, `RemoveFromCollection`, and `SetCollectionName`. Removing the last kind-2 theme throws "A .ktheme collection cannot be empty." `SetCollectionName` re-saves through `ExportCollection` and requires `IsCollection`. A single-theme file and a version 2 archive are not that path. Use `SetDirectoryArchiveName` for an archive.

## Next bump

Raise `DEFAULT_THEME_PALETTE_CONTAINER_VERSION` only when a version 1 reader cannot parse a new single-theme or kind-2 layout. A directory archive is already version 2 and does not use that constant.

1. Add a case in `ReadVersionedHeader` for the new version. Leave the version 1 and version 2 cases in place.
2. Keep the matching writers on the new `ContainerVersion`. Leave `WriteDirectoryArchive` on `DirectoryArchiveVersion` unless the archive layout itself changes.
3. Confirm `UpgradeContainer` rewrites a saved version 1 file, leaves a version 2 archive unchanged, and that `ImportWithUpgrade` still loads the older file without replacing it.
4. Do not bump the container version for another optional tail such as `KPTH`.
5. Do not set `DEFAULT_THEME_PALETTE_CONTAINER_VERSION` to 2. That would make every new single-theme `.ktheme` unreadable by version 1 readers.
