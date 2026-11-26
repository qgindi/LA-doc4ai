# Operator `Au.Types.FolderPath.operator +`

Calls `System.IO.Path.Join` and `Au.More.Path2.PrefixLongPathIfNeed`.
Example:`string s = folders.Desktop + "file.txt";`

```csharp
public static string operator +(FolderPath fp, string append)
```

##### Parameters

- *fp*  (`Au.Types.FolderPath`)
- *append*  (`string`)

##### Returns

`string`

##### Exceptions

- `ArgumentException`:
  *fp* is empty.