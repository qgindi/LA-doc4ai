# Method `Au.More.PathFilter.AddExcludePatterns`

Adds exclude patterns.

```csharp
public void AddExcludePatterns(params ReadOnlySpan<string> patterns)
```

##### Parameters

- *patterns*  (`ReadOnlySpan<string>`):
  Zero or more glob paterns. See `Au.More.PathFilter`.

##### Exceptions

- `ArgumentException`:
  A pattern is empty or contains an empty part or invalid wildcard expression.