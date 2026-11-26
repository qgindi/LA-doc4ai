# Method `Au.More.EnumUI<T>.AddTo`

## Overload 1

Adds enum members to a `Au.popupMenu` menu as checkbox-items (if it's a `[Flags]` enum) or radio-items.

```csharp
public void AddTo(popupMenu m, TEnum init = default)
```

##### Parameters

- *m*  (`Au.popupMenu`):
  Menu.
- *init*  (`TEnum`):
  Initial value.

* * *

## Overload 2

Adds members of a `[Flags]` enum as checkboxes to a WPF panel.

```csharp
public void AddTo(Panel container, TEnum init = default)
```

##### Parameters

- *container*  (`Panel`):
  `System.Windows.Controls.StackPanel`, `System.Windows.Controls.WrapPanel` or `System.Windows.Controls.Grid`. If `Grid` without columns, adds 2 columns.
- *init*  (`TEnum`):
  Initial value.

* * *

## Overload 3

Adds members of a non-`[Flags]` enum to a WPF `System.Windows.Controls.ComboBox` or other `System.Windows.Controls.Primitives.Selector`-based control.

```csharp
public void AddTo(Selector container, TEnum init = default)
```

##### Parameters

- *container*  (`Selector`):
  A `ComboBox` or other `Selector`-based control.
- *init*  (`TEnum`):
  Initial value.