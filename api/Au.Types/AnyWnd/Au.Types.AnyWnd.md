# Struct `Au.Types.AnyWnd`

Used for parameters of functions that need a window handle as `Au.wnd` but also accept a WPF window/element, winforms form/control and window handle as `nint`.

```csharp
public struct AnyWnd
```

##### Remarks

Has implicit conversions from:

- `wnd` - window handle.
- `nint` - window handle.
- `System.Windows.DependencyObject` - WPF window or element.
- `System.Windows.Forms.Control` - `Form` or control.

### Properties

`Hwnd`, `IsEmpty`