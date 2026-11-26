# Method `Au.More.Path2.IsUri`

Returns `true` if the string starts with a URI scheme (known or not) and `':'` character.

```csharp
public static bool IsUri(ReadOnlySpan<char> s)
```

##### Parameters

- *s*  (`ReadOnlySpan<char>`):
  A URI or path or any string or `null`.

##### Returns

`bool`

#### Remarks

URI examples: `"https:"`, `"https://www.x.com"`, `"file:///path"`, `"shell:something"`.