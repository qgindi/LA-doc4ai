# Constructor of `Au.Types.FLQuery`

```csharp
public FLQuery(string directory, PathFilter filter = null, FLFlags flags = 0)
```

##### Parameters

- *directory*  (`string`)
- *filter*  (`Au.More.PathFilter`)
- *flags*  (`Au.Types.FLFlags`):
  Enum: Recurse, RecurseFollowLinks, SkipHidden, SkipHiddenSystem, IgnoreInaccessible.

##### Exceptions

- `ArgumentException`:
  - *directory* - not full path.
  - *filter* - a glob pattern is empty or contains an empty part or invalid wildcard expression.