# Method `Au.print.replace`

Replaces text in the output window in the range of the last mark with the specified name.

```csharp
public static void replace(string mark, string newText)
```

##### Parameters

- *mark*  (`string`):
  Mark name.
- *newText*  (`string`):
  The replacement text. Tags not supported.

#### Examples

```csharp
print.it("<>Progress: <mark progress><> (example)");
for (int i = 0; i <= 100; i += 5) { print.replace("progress", $"{i}%"); 100.ms(); }
```