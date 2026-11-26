# Property `Au.Types.FLQuery.FileNames`

Enumerates files in the directory. Gets their filenames and returns `string[]`.

```csharp
public string[] FileNames { get; }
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

`string[]`