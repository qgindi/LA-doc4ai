# Method `Au.filesystem.list`

Use this method to enumerate files and/or directories and get their paths and other properties.

Use like `foreach (var f in filesystem.list(@"C:\path").Files) { print.it(f, f.Size); }`.

```csharp
public static FLQuery list(string directory, PathFilter filter = null, FLFlags flags = 0)
```

##### Parameters

- *directory*  (`string`):
  Directory path. Must be full path.
- *filter*  (`Au.More.PathFilter`):
  
  Can be used to specify what to include or/and exclude. Glob patterns must be relative to *directory*.
  
  - Example: `new(["*.txt", "**/*.cs"], ["notThisDir/", "**/*.tmp"])`.
  - Example: `new("*.txt|**/*.cs", "notThisDir/|**/*.tmp")`.
  - Example: `"*.txt|**/*.cs||notThisDir/|**/*.tmp"`.
  - Example: `new() { DirectoryFilter = e => e.Name.Like("abc*") }`.
- *flags*  (`Au.Types.FLFlags`):
  Specifies whether to enumerate subdirectories too, enumerate link targets, ignore inaccessible directories (avoid exceptions), skip hidden files.

##### Returns

`Au.Types.FLQuery`

An object that performs the enumeration when a method or property is called.

##### Exceptions

- `ArgumentException`:
  Not full path.