# Operator `Au.Types.WContains.implicit operator`

Converts from string to `Au.wndChildFinder`, `Au.elmFinder`, `Au.uiimageFinder` or `Au.ocrFinder`.
See`Au.wnd.find`.

```csharp
public static implicit operator WContains(string s)
```

##### Parameters

- *s*  (`string`)

##### Returns

`Au.Types.WContains`

##### Exceptions

- `Exception`:
  Exceptions of constructor of `Au.wndChildFinder`, `Au.elmFinder`, `Au.uiimageFinder` or `Au.ocrFinder`.