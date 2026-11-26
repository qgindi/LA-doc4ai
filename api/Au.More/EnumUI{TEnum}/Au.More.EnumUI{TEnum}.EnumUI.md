# Constructor of `Au.More.EnumUI<T>`

## Overload 1

```csharp
public EnumUI(bool sort = false)
```

##### Parameters

- *sort*  (`bool`):
  Sort by name.

* * *

## Overload 2

```csharp
public EnumUI((TEnum value, string text)[] items, bool sort = false)
```

##### Parameters

- *items*  (`(TEnum value, string text)[]`):
  Enum members and their text/tooltip. Optional. Text can be: `null`, `"text"`, `"text|tooltip"`, `"|tooltip"`.
- *sort*  (`bool`):
  Sort by name.

* * *

## Overload 3

```csharp
public EnumUI(Func<EnumUI<TEnum>.ItemData, bool> itemFunc, bool sort = false)
```

##### Parameters

- *itemFunc*  (`Func<Au.More.EnumUI<TEnum>.Au.More.EnumUI-1.ItemData, bool>`):
  This callback function is called for each enum member, with the value and name. Can set text and tooltip. Return `true` to add.
- *sort*  (`bool`):
  Sort by name.

* * *

## Overload 4

Adds enum members to a `Au.popupMenu` menu as checkbox-items (if it's a `[Flags]` enum) or radio-items.

```csharp
public EnumUI(popupMenu m, TEnum init = default, (TEnum value, string text)[] items = null, bool sort = false)
```

##### Parameters

- *m*  (`Au.popupMenu`):
  Menu.
- *init*  (`TEnum`):
  Initial value.
- *items*  (`(TEnum value, string text)[]`):
  Enum members and their text/tooltip. Optional. Text can be: `null`, `"text"`, `"text|tooltip"`, `"|tooltip"`.
- *sort*  (`bool`):
  Sort by name.

#### Examples

```csharp
var m = new popupMenu();
var f = new EnumUI<KMod>(m, KMod.Ctrl|KMod.Alt); //a [Flags] enum
m.Separator();
var e = new EnumUI<DayOfWeek>(m, DateTime.Today.DayOfWeek); //a non-[Flags] enum
m.Show();
print.it(f.Result);
print.it(e.Result);
```

### See Also

`popupMenu.AddEnum<TEnum>`

* * *

## Overload 5

Adds members of a `[Flags]` enum as checkboxes to a WPF panel.

```csharp
public EnumUI(Panel container, TEnum init = default, (TEnum value, string text)[] items = null, bool sort = false)
```

##### Parameters

- *container*  (`Panel`):
  `System.Windows.Controls.StackPanel`, `System.Windows.Controls.WrapPanel` or `System.Windows.Controls.Grid`. If `Grid` without columns, adds 2 columns.
- *init*  (`TEnum`):
  Initial value.
- *items*  (`(TEnum value, string text)[]`):
  Enum members and their text/tooltip. Optional. Text can be: `null`, `"text"`, `"text|tooltip"`, `"|tooltip"`.
- *sort*  (`bool`):
  Sort by name.

#### Examples

With `Au.wpfBuilder`.

```csharp
b.R.StartStack(vertical: true);
var e = new EnumUI<KMod>(b.Panel, KMod.Ctrl|KMod.Alt);
b.End();
...
print.it(e.Result);
```

### See Also

[wpfBuilder.AddEnum\[\[lt\]\]TEnum\[\[gt\]\]](🔗)

* * *

## Overload 6

Adds members of a non-`[Flags]` enum to a WPF `System.Windows.Controls.ComboBox` or other `System.Windows.Controls.Primitives.Selector`-based control.

```csharp
public EnumUI(Selector container, TEnum init = default, (TEnum value, string text)[] items = null, bool sort = false)
```

##### Parameters

- *container*  (`Selector`):
  A `ComboBox` or other `Selector`-based control.
- *init*  (`TEnum`):
  Initial value.
- *items*  (`(TEnum value, string text)[]`):
  Enum members and their text/tooltip. Optional. Text can be: `null`, `"text"`, `"text|tooltip"`, `"|tooltip"`.
- *sort*  (`bool`):
  Sort by name.

#### Examples

```csharp
b.R.Add("Dock", out ComboBox cb1);
var e = new EnumUI<Dock>(cb1);
...
print.it(e.Result);
```