# Shared

The Krypton Standard Toolkit uses Win32 P/Invoke through the internal **`Krypton.Shared`** assembly. Call sites in Toolkit, Ribbon, Navigator, Workspace, Docking, and Utilities continue to use the `PI` and `Libraries` types in the `Krypton.Toolkit` namespace.

## Topics

- [LibraryImport dual-path interop](Shared/LibraryImportDualPathInterop.md) — `[LibraryImport]` on modern TFMs with `[DllImport]` fallback for .NET Framework
- [ThrowHelper](Shared/ThrowHelper.md)

## Related documentation

- [Cross-project Source Linking](../Contributing/CrossProjectSourceLinking.md) — build and packaging notes for `Krypton.Shared.dll`
