# Method `Au.More.Dpi.Scale`

## Overload 1

Scales `int` if the specified DPI isn't 96 (100%).

```csharp
public static int Scale(int i, DpiOf dpiOf)
```

##### Parameters

- *i*  (`int`)
- *dpiOf*  (`Au.Types.DpiOf`)

##### Returns

`int`

* * *

## Overload 2

Scales `Au.Types.SIZE` if the specified DPI isn't 96 (100%).

```csharp
public static SIZE Scale(SIZE z, DpiOf dpiOf)
```

##### Parameters

- *z*  (`Au.Types.SIZE`)
- *dpiOf*  (`Au.Types.DpiOf`)

##### Returns

`Au.Types.SIZE`

* * *

## Overload 3

Scales `double` if the specified DPI isn't 96 (100%).

```csharp
public static int Scale(double d, DpiOf dpiOf, bool roundUp = false)
```

##### Parameters

- *d*  (`double`)
- *dpiOf*  (`Au.Types.DpiOf`)
- *roundUp*  (`bool`):
  When converting to `int`, round up. If `false`, rounds up or down, to the nearest integer.

##### Returns

`int`

* * *

## Overload 4

Scales `System.Windows.Size` if the specified DPI isn't 96 (100%).

```csharp
public static SIZE Scale(Size z, DpiOf dpiOf, bool roundUp = false)
```

##### Parameters

- *z*  (`Size`)
- *dpiOf*  (`Au.Types.DpiOf`)
- *roundUp*  (`bool`):
  When converting to `int`, round up. If `false`, rounds up or down, to the nearest integer.

##### Returns

`Au.Types.SIZE`

* * *

## Overload 5

Scales `Au.Types.RECT` if the specified DPI isn't 96 (100%).

```csharp
public static RECT Scale(RECT r, DpiOf dpiOf)
```

##### Parameters

- *r*  (`Au.Types.RECT`)
- *dpiOf*  (`Au.Types.DpiOf`)

##### Returns

`Au.Types.RECT`