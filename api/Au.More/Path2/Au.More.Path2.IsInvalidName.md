# Method `Au.More.Path2.IsInvalidName`

Returns `true` if name cannot be used for a file name, eg contains `'\\'`etc characters or is empty.
More info:`Au.More.Path2.MakeValidName`.

```csharp
public static bool IsInvalidName(string name)
```

##### Parameters

- *name*  (`string`):
  Any string. Example: `"name.txt"`. Can be `null`.

##### Returns

`bool`