# Method `Au.filesystem.rename`

Renames file or directory.

```csharp
public static void rename(string path, string newName, FIfExists ifExists = FIfExists.Fail)
```

##### Parameters

- *path*  (`string`):
  Full path.
- *newName*  (`string`):
  New name without path. Example: `"name.txt"`.
- *ifExists*  (`Au.Types.FIfExists`):
  Enum: Fail, Delete, RenameExisting, MergeDirectory, RenameNew.

##### Exceptions

- `ArgumentException`:
  - *path* is not full path (see `Au.More.Path2.IsFullPath`).
  - *newName* is invalid filename.
- `FileNotFoundException`:
  *path* not found.
- `Au.Types.AuException`:
  Failed.

#### Remarks

Uses API `MoveFileEx`.