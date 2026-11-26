# Operator `Au.More.PathFilter.implicit operator`

Implicit conversion string to `PathFilter`.

```csharp
public static implicit operator PathFilter(string s)
```

##### Parameters

- *s*  (`string`):
  Zero or more include patterns separated by `|`, optionally followed by `||` and exclude patterns separated by `|`. Like `"include1|include2||exclude1|exclude2"`.

##### Returns

`Au.More.PathFilter`