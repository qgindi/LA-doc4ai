# Class `Au.More.PathFilter`

Performs file system enumeration include/exclude/recurse filtering using glob patterns or/and callback functions.

```csharp
public class PathFilter
```

##### Remarks

A glob pattern is a string with wildcard characters to match multiple file paths in a directory.

Glob pattern syntax:

- A glob pattern consists of one or more parts separated by `/`, like `"dir1/dir2/*.txt"`. The parts match path components separated by `\` or `/`.
- Character `?` matches any single character except `\` and `/`.
- Character `*` matches zero or more characters except `\` and `/`.
- Pattern that ends like `abc` matches file or directory `abc`, but not its descendants.
- Pattern that ends like `abc/` matches directory `abc` and its descendants.
- Pattern that ends like `abc/**` matches only descendants of directory `abc`.
- `**/` in patterns like `**/abc` and `ab/**/cd` matches zero or more path components (directory names), including their trailing separators.
- A pattern part starting with `**` is a [wildcard expression](🔗).
- Case-insensitive.
- Pattern with prefix `f:` matches only files. Prefix `d:` - only directories. This is supported only by methods that know whether a path is a file or directory, eg `filesystem.list` and `filesystem.copy`. The prefix is case-sensitive, and is ignored if followed by `/` or `\`.

Examples:

- `*.txt` matches txt files, except those in subdirectories.
- `**/*.txt` matches txt files anywhere.
- `abc/*.txt` matches txt files in directory `abc` but not in its subdirectories.
- `abc/**/*.txt` matches txt files in directory `abc` and its subdirectories.
- `abc/**` matches everything in directory `abc`.
- `abc/` matches directory `abc` and everything in it. Note the `/` at the end.
- `**/abc/` matches directory `abc` (which can be anywhere) and everything in it.

The glob part separator character is `/`, but also can be used `\` if the pattern does not contain regular expressions containing `\`. All separators in a pattern must be the same character. It does not have to mach separators in paths.

The glob matching is performed on path strings only, without accessing the file system.

##### Inheritance

`object` → `PathFilter`

### Constructors

`PathFilter()`, `PathFilter(Strings, Strings)`

### Properties

`DirectoryFilter`, `FileFilter`

### Methods

`AddExcludePatterns`, `AddIncludePatterns`, `Filter<T>`, `IsEmpty`, `ShouldInclude`, `ShouldRecurse`

### Operators

`implicit operator PathFilter(string)`