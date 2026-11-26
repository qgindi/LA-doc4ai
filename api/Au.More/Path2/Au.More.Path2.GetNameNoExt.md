# Method `Au.More.Path2.GetNameNoExt`

Gets filename without extension.

```csharp
public static string GetNameNoExt(string path)
```

##### Parameters

- *path*  (`string`):
  Path or filename. Can be `null`.

##### Returns

`string`

#### Remarks

If *path* ends with a directory separator, removes it and calls `System.IO.Path.GetFileName`. Else calls `System.IO.Path.GetFileNameWithoutExtension`.