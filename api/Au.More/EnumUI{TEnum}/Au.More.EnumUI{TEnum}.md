# Class `Au.More.EnumUI<TEnum>`

Adds enum members to a `Au.popupMenu` menu or WPF control, and gets the selected value(s).

```csharp
public class EnumUI<TEnum> where TEnum : unmanaged, Enum
```

##### Type Parameters

| Name | Description |
| --- | --- |
| TEnum |  |

##### Inheritance

`object` → `EnumUI<TEnum>`

### Constructors

`EnumUI(popupMenu, TEnum, (TEnum value, string text)[], bool)`, `EnumUI(bool)`, `EnumUI(Func<ItemData, bool>, bool)`, `EnumUI((TEnum value, string text)[], bool)`, `EnumUI(Panel, TEnum, (TEnum value, string text)[], bool)`, `EnumUI(Selector, TEnum, (TEnum value, string text)[], bool)`

### Properties

`Result`

### Methods

`AddTo`, `AddTo`, `AddTo`