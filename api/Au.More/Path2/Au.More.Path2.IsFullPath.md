# Method `Au.More.Path2.IsFullPath`

Returns `true` if the string is full path, like `@"C:\a\b.txt"` or `@"C:"` or `@"\\server\share\..."`:

```csharp
public static bool IsFullPath(ReadOnlySpan<char> path, bool orEnvVar = false)
```

##### Parameters

- *path*  (`ReadOnlySpan<char>`):
  Any string. Can be `null`.
- *orEnvVar*  (`bool`):
  Also return `true` if starts with `"%environmentVariable%"` or `"%folders.Folder%"`. Note: this function does not check whether the variable/folder exists; for it use `Au.More.Path2.IsFullPathExpand` instead.

##### Returns

`bool`

#### Remarks

Returns `true` if *path* matches one of these wildcard patterns (with `'\\'` or `'/'`):

- `@"?:\*"` - local path, like `@"C:\a\b.txt"`. Here `?` is A-Z, a-z.
- `@"?:"` - drive name, like `@"C:"`. Here `?` is A-Z, a-z.
- `@"\\*"` - network path, like `@"\\server\share\..."`. Or has prefix `@"\\?\"`.

Supports only filesystem paths. Returns `false` if *path* is URL (`Au.More.Path2.IsUri`) or starts with `"::"`.