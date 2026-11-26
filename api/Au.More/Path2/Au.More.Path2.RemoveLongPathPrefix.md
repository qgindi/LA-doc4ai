# Method `Au.More.Path2.RemoveLongPathPrefix`

If *path* starts with `@"\\?\"`prefix, removes it.
If*path* starts with `@"\\?\UNC\"` prefix, removes `@"?\UNC\"`.

```csharp
public static string RemoveLongPathPrefix(string path)
```

##### Parameters

- *path*  (`string`):
  Path. Can be `null`.
  Must not start with`"%environmentVariable%"`. This function does not expand it. See `Au.More.Path2.Expand`.

##### Returns

`string`