# Property `Au.Types.FLQuery.Directories`

Enumerates directories in the directory. Gets their paths and other properties.

```csharp
public FLFile[] Directories { get; }
```

##### Exceptions

- `ArgumentException`:
  *directory* is not full path.
- `DirectoryNotFoundException`:
  The specified directory does not exist.
- `UnauthorizedAccessException`:
  A directory is inaccessible. See `Au.Types.FLFlags.IgnoreInaccessible`.
- `IOException`:
  Failed.

##### Property Value

`Au.Types.FLFile[]`

Array. Unlike `Au.Types.FLQuery.Enumerate`, this function returns when the file system enumeration ends.

#### Remarks

For NTFS links (symbolic links, mount points etc) gets link info, not target info.

When enumerating recursively, the order of results is depth-first (each directory is immediately followed by all its descendants).