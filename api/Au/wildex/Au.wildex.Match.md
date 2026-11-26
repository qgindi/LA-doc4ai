# Method `Au.wildex.Match`

Compares a string with the [wildcard expression](🔗) used to create this `Au.wildex`. Returns `true` if they match.

```csharp
public bool Match(ReadOnlySpan<char> s)
```

##### Parameters

- *s*  (`ReadOnlySpan<char>`):
  String. If `null`, returns `false`. If `""`, returns `true` if it was `""` or `"*"` or a regular expression that matches `""`.

##### Returns

`bool`