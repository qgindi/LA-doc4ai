# Class `Au.Types.FLFile`

Contains file or directory properties retrieved by a file system enumeration function.

```csharp
public class FLFile
```

##### Remarks

Has implicit conversion to string (full path).

Can be used like `foreach (var v in filesystem.list(directory).All) print.it(v, v.Name, v.IsDirectory);`.

##### Inheritance

`object` → `FLFile`

### Constructors

`FLFile(in FLEntry)`

### Properties

`Attributes`, `CreationTimeUtc`, `Depth`, `Extension`, `IsDirectory`, `IsLink`, `LastWriteTimeUtc`, `Name`, `NameSpan`, `Path`, `RelativePath`, `RelativePathSpan`, `Size`

### Methods

`ToString`

### Operators

`implicit operator string(FLFile)`