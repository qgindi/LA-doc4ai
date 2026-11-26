# Enum `Au.Types.FLFlags`

Flags for file system enumeration methods.

```csharp
[Flags]
public enum FLFlags
```

## Fields

### `IgnoreInaccessible`

Don't throw exception when fails to enumerate the directory or a subdirectory because of its security settings.

### `Recurse`

Get all descendants, not just direct children. Don't follow file system links.

### `RecurseFollowLinks`

Get all descendants, not just direct children. Follow file system links (symbolic links, junctions, mount points) to directories.
Includes flag`Recurse`.

### `SkipHidden`

Skip files and subdirectories (and their descendants) that have `Hidden` attribute.

### `SkipHiddenSystem`

Skip files and subdirectories (and their descendants) that have `Hidden` and `System`attributes (both).
These files/directories usually are created and used only by the operating system.
Without this flag, skips only the hidden-system directory`$Recycle.Bin` when enumerating a root directory like `@"C:\"`.