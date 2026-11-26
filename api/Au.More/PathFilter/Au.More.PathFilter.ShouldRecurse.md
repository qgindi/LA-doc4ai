# Method `Au.More.PathFilter.ShouldRecurse`

Returns `true` if the directory should be enumerated because some paths inside it can match.

```csharp
public bool ShouldRecurse(ReadOnlySpan<char> relativeDirPath)
```

##### Parameters

- *relativeDirPath*  (`ReadOnlySpan<char>`):
  Relative path.

##### Returns

`bool`

#### Remarks

Assumes top-down enumeration, i.e. parent directories were already checked.