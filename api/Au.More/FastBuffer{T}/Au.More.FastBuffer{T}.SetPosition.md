# Method `Au.More.FastBuffer<T>.SetPosition`

Sets the position for next `Au.More.FastBuffer<T>.Write` or `Au.More.FastBuffer<T>.TryRead`.
Note: the write/read methods update the position.

```csharp
public void SetPosition(int value)
```

##### Parameters

- *value*  (`int`)

##### Exceptions

- `ArgumentOutOfRangeException`:
  The setter throws if the value is negative or > `Au.More.FastBuffer<T>.n`.