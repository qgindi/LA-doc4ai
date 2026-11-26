# Method `Au.filesystem.more.getFinalPath`

Gets full normalized path of an existing file or directory or symbolic link target.

```csharp
public static bool getFinalPath(string path, out string result, bool ofSymlink = false, FPFormat format = FPFormat.PrefixIfLong)
```

##### Parameters

- *path*  (`string`):
  Full or relative path. Supports environment variables (see `Au.More.Path2.Expand`).
- *result*  (`string`):
  Receives full path, or `null` if failed.
- *ofSymlink*  (`bool`):
  If *path* is of a link (symbolic link, junction, mount point), get final path of the link, not of its target.
- *format*  (`Au.Types.FPFormat`):
  Result format.

##### Returns

`bool`

`false` if failed. For example, the file/directory does not exist, or link target does not exist (then succeeds only with `ofSymlink: true`). Supports `Au.lastError`.

##### Exceptions

- `ArgumentException`:
  Not full path.

#### Remarks

Calls API `GetFinalPathNameByHandle`.

### See Also

`Au.shortcutFile.getTarget`