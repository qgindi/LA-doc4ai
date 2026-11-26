# Property `Au.Types.FLEntry.IsLink`

`true` if it's a file system link (symbolic link, junction or mount point) to a file or directory.

```csharp
public bool IsLink { get; }
```

##### Property Value

`bool`

#### Remarks

To get the link target: `Au.filesystem.more.getFinalPath`.