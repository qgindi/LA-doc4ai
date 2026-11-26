# Property `Au.More.FastBuffer<T>.Position`

Gets the position used for next `Au.More.FastBuffer<T>.Write` or `Au.More.FastBuffer<T>.TryRead`.
Note: the write/read methods update the position.

```csharp
public int Position { get; }
```

##### Exceptions

- `ArgumentOutOfRangeException`:
  The setter throws if the value is negative or > `Au.More.FastBuffer<T>.n`.

##### Property Value

`int`