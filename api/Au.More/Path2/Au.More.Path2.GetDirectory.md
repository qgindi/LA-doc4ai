# Method `Au.More.Path2.GetDirectory`

Gets the parent directory path from *path*.
Examples:`@"C:\path\name.ext"` -> `@"C:\path"`; `@"C:\path\name\"` -> `@"C:\path"`; `@"C:\path"` -> `@"C:\"`; `@"name.ext"` -> `null`.

```csharp
public static string GetDirectory(string path, bool withSeparator = false)
```

##### Parameters

- *path*  (`string`):
  Path or filename. Can be `null`.
- *withSeparator*  (`bool`):
  Don't remove path separator character(s) at the end of the result.

##### Returns

`string`

`null` if there is no parent directory.

#### Remarks

Calls `System.IO.Path.GetDirectoryName`, after removing trailing directory separators from *path*.