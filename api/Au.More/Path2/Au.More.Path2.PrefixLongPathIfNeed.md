# Method `Au.More.Path2.PrefixLongPathIfNeed`

Calls `Au.More.Path2.PrefixLongPath` if *path* is longer than `Au.More.Path2.MaxSafeDirectoryPathLength` (247).

```csharp
public static string PrefixLongPathIfNeed(string path)
```

##### Parameters

- *path*  (`string`):
  Path. Can be `null`.
  Must not start with`"%environmentVariable%"`. This function does not expand it. See `Au.More.Path2.Expand`.

##### Returns

`string`