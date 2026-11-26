# Method `Au.More.Path2.GetName`

Gets the filename from *path*.
Examples:`@"C:\path\name.ext"` -> `@"name.ext"`; `@"C:\path\name\"` -> `@"name"`; `@"name.ext"` -> `@"name.ext"`.

```csharp
public static string GetName(string path)
```

##### Parameters

- *path*  (`string`):
  Path or filename. Can be `null`.

##### Returns

`string`

Returns *path* if there is no directory separator.

#### Remarks

Calls `System.IO.Path.GetFileName`, after removing trailing directory separators from *path*.