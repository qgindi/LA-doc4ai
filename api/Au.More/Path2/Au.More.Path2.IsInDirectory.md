# Method `Au.More.Path2.IsInDirectory`

Returns `true` if *path* is inside directory *directory*.

```csharp
public static bool IsInDirectory(ReadOnlySpan<char> path, ReadOnlySpan<char> directory, bool orEquals = false)
```

##### Parameters

- *path*  (`ReadOnlySpan<char>`):
  A path. Can end in a directory separator; it's ignored.
- *directory*  (`ReadOnlySpan<char>`):
  A directory path. Can end in a directory separator; it's ignored. Case-insensitive.
- *orEquals*  (`bool`):
  Also return `true` if *path* equals *directory* (ignoring trailing separators).

##### Returns

`bool`

#### Remarks

Does not normalize paths before comparing. For example, different directory separators don't match. Just trims trailing separator(s) from both strings.