# Struct `Au.Types.Strings`

Used for function parameters to specify multiple strings.
Callers can pass a string like`"One|Two|Three"` or `string[]` or `List<string>` or some other `IEnumerable<string>`.
Has implicit conversions from these types. Can be assigned collection initializer like`["a", "b"]`. Can be used with `foreach`.

```csharp
public struct Strings : IEnumerable<string>
```

### Methods

`Create`, `ToArray`