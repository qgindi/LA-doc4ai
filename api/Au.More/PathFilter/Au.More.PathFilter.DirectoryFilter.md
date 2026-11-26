# Property `Au.More.PathFilter.DirectoryFilter`

This callback function is called for each directory (and not file) that would be included in results.
Return:

- `true` - include the directory (if not already excluded) and its descendants (if enumerating recursively and descendants would be included). See also: `Au.Types.FLEntry.DirInclude`, `Au.Types.FLEntry.DirRecurse`.
- `false` - exclude the directory and its descendants.

```csharp
public Func<FLEntry, bool> DirectoryFilter { get; set; }
```

##### Property Value

`Func<Au.Types.FLEntry, bool>`

#### Remarks

Called by methods that enumerate files/directories.

When enumerating recursively, called even if the directory entry is excluded, to determine whether its descendands can be included.

Called only when the directory or its descendants would be included, after passing other filters (flags, file/directory, glob patterns).

Cannot re-include anything that is excluded. For example, when getting only files, returning `true` includes descendant files but not the directory.