# Enum `Au.Types.FCFlags`

Flags for `Au.filesystem.copy`.
Used only when copying a directory.

```csharp
[Flags]
public enum FCFlags
```

## Fields

### `IgnoreInaccessible`

If fails to get the contents of the directory or a subdirectory because of its security settings, don't throw exception but assume that the [sub]directory is empty.

### `NoEmptyDirectories`

Don't create subdirectories that after applying all filters would be empty.

### `SkipHiddenSystem`

Skip files and subdirectories (and their descendants) that have `Hidden` and `System`attributes (both).
These files/directories usually are created and used only by the operating system.
Without this flag, skips only the hidden-system directory`$Recycle.Bin` when enumerating a root directory like `@"C:\"`.