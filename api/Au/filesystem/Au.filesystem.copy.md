# Method `Au.filesystem.copy`

Copies file or directory.

```csharp
public static void copy(string path, string newPath, FIfExists ifExists = FIfExists.Fail, FCFlags copyFlags = 0, PathFilter filter = null)
```

##### Parameters

- *path*  (`string`):
  Full path.
- *newPath*  (`string`):
  
  Full path of the destination.

  > **Note:**
  > It is not the new parent directory. See `Au.filesystem.copyTo`.
- *ifExists*  (`Au.Types.FIfExists`):
  Enum: Fail, Delete, RenameExisting, MergeDirectory, RenameNew.
- *copyFlags*  (`Au.Types.FCFlags`):
  Options used when copying a directory.
- *filter*  (`Au.More.PathFilter`):
  
  Can be used to specify what to include or/and exclude. Glob patterns must be relative to *directory*.
  
  - Example: `new(["*.txt", "**/*.cs"], ["notThisDir/", "**/*.tmp"])`.
  - Example: `new("*.txt|**/*.cs", "notThisDir/|**/*.tmp")`.
  - Example: `"*.txt|**/*.cs||notThisDir/|**/*.tmp"`.
  - Example: `new() { DirectoryFilter = e => e.Name.Like("abc*") }`.

##### Exceptions

- `ArgumentException`:
  *path* or *newPath* is not full path (see `Au.More.Path2.IsFullPath`).
- `FileNotFoundException`:
  *path* not found.
- `Au.Types.AuException`:
  Failed.

#### Remarks

Uses API `CopyFileEx` and `CreateDirectoryEx`.
On Windows 7 does not copy security properties; sets default.
Does not copy symbolic links (silently skips, no exception) if this process is not running as administrator.
Creates the destination directory if does not exist (see`Au.filesystem.createDirectory`).