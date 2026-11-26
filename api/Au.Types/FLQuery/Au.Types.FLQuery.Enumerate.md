# Method `Au.Types.FLQuery.Enumerate`

## Overload 1

Enumerates files and/or directories in the directory, using a callback function to create objects of desired type.

```csharp
public IEnumerable<TResult> Enumerate<TResult>(Func<FLEntry, TResult> transform, bool? files = null)
```

##### Parameters

- *transform*  (`Func<Au.Types.FLEntry, TResult>`):
  A function that creates objects of desired type.
- *files*  (`bool?`):
  
  Get files, directories or both:
  
  - `true` - files only.
  - `false` - directories only.
  - `null` - all.

##### Returns

`IEnumerable<TResult>`

An enumerable collection of objects created by the `transform` function. The file system enumeration starts when the caller starts to enumerate the collection, and ends when the caller ends to enumerate it.

##### Exceptions

- `ArgumentException`:
  *directory* is not full path.
- `DirectoryNotFoundException`:
  The specified directory does not exist.
- `UnauthorizedAccessException`:
  A directory is inaccessible. See `Au.Types.FLFlags.IgnoreInaccessible`.
- `IOException`:
  Failed.

##### Type Parameters

- `TResult`

#### Remarks

For NTFS links (symbolic links, mount points etc) gets link info, not target info.

When enumerating recursively, the order of results is depth-first (each directory is immediately followed by all its descendants).

* * *

## Overload 2

Enumerates files and directories in the directory. Gets their paths and other properties.

```csharp
public IEnumerable<FLFile> Enumerate(bool? files = null)
```

##### Parameters

- *files*  (`bool?`):
  
  Get files, directories or both:
  
  - `true` - files only.
  - `false` - directories only.
  - `null` - all.

##### Returns

`IEnumerable<Au.Types.FLFile>`

Enumerable collection. The file system enumeration starts when the caller starts to enumerate the collection, and ends when the caller ends to enumerate it.

##### Exceptions

- `ArgumentException`:
  *directory* is not full path.
- `DirectoryNotFoundException`:
  The specified directory does not exist.
- `UnauthorizedAccessException`:
  A directory is inaccessible. See `Au.Types.FLFlags.IgnoreInaccessible`.
- `IOException`:
  Failed.

#### Remarks

For NTFS links (symbolic links, mount points etc) gets link info, not target info.

When enumerating recursively, the order of results is depth-first (each directory is immediately followed by all its descendants).