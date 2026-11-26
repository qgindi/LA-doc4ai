# Class `Au.More.Path2`

File path string functions. Complements `System.IO.Path`.

```csharp
public static class Path2
```

##### Remarks

Most functions of this class work with strings and don't access the file system. Several functions query file system info.

Functions of this class don't throw exceptions when path is invalid (path format, invalid characters). Only `Au.More.Path2.Normalize` throws exception if not full path.

##### Inheritance

`object` → `Path2`

### Fields

`MaxSafeDirectoryPathLength`, `MaxSafeFilePathLength`

### Methods

`Expand`, `GetDirectory`, `GetName`, `GetNameNoExt`, `IsFullPath`, `IsFullPathExpand`, `IsFullPathExpand`, `IsInDirectory`, `IsInvalidName`, `IsInvalidNameChar`, `IsInvalidPathChar`, `IsUri`, `Join`, `MakeUnique`, `MakeValidName`, `Normalize`, `PrefixLongPath`, `PrefixLongPathIfNeed`, `RemoveLongPathPrefix`