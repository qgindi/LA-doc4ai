# Property `Au.More.PathFilter.FileFilter`

This callback function is called for each file (and not directory) that would be included in results.
Return`true` to confirm, or `false` to exclude it.

```csharp
public Func<FLEntry, bool> FileFilter { get; set; }
```

##### Property Value

`Func<Au.Types.FLEntry, bool>`

#### Remarks

Called by methods that enumerate files/directories.

Not called for files excluded by the specified flags or glob patterns.