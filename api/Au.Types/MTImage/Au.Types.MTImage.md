# Struct `Au.Types.MTImage`

Used for menu/toolbar function parameters to specify an image in different ways (file path, `System.Drawing.Image` object, etc).

```csharp
public struct MTImage
```

##### Remarks

Has implicit conversions from `string`, `System.Drawing.Image`, `Au.icon`, `Au.Types.StockIcon`, `Au.Types.FolderPath`.
More info:`Au.Types.MTBase`.

### Operators

`implicit operator MTImage(FolderPath)`