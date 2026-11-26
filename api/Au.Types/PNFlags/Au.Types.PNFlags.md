# Enum `Au.Types.PNFlags`

Flags for `Au.More.Path2.Normalize`.

```csharp
[Flags]
public enum PNFlags
```

## Fields

### `CanBeUrlOrShell`

If path is not a file-system path but looks like URI (eg `"http:..."` or `"file:..."` or `"shell:..."`) or starts with `"::"`, don't throw exception and don't process more (only expand environment variables).

### `DontExpandDosPath`

Don't call API `GetLongPathName`.

### `DontPrefixLongPath`

Don't call `Au.More.Path2.PrefixLongPathIfNeed`.

### `DontRemoveEndSeparator`

Don't remove `\` character at the end.