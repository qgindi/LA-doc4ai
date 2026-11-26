# Constructor of `Au.More.PathFilter`

## Overload 1

```csharp
public PathFilter()
```

* * *

## Overload 2

This constructor calls `Au.More.PathFilter.AddIncludePatterns` and `Au.More.PathFilter.AddExcludePatterns`.

```csharp
public PathFilter(Strings include = default, Strings exclude = default)
```

##### Parameters

- *include*  (`Au.Types.Strings`):
  One or more include patterns, like `"pattern1|pattern2"` or `["pattern1", "pattern2"]`. See `Au.More.PathFilter`, `Au.More.PathFilter.AddIncludePatterns`.
- *exclude*  (`Au.Types.Strings`):
  One or more exclude patterns, like `"pattern1|pattern2"` or `["pattern1", "pattern2"]`. See `Au.More.PathFilter`, `Au.More.PathFilter.AddExcludePatterns`.

##### Exceptions

- `ArgumentException`:
  An invalid glob pattern. Empty or contains an invalid wildcard expression.