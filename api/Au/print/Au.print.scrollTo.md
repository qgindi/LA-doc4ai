# Method `Au.print.scrollTo`

Scrolls the output window to the start of the last mark with the specified name.

```csharp
public static void scrollTo(string mark)
```

##### Parameters

- *mark*  (`string`):
  Mark name.

#### Examples

```csharp
print.it("text\nbefore");
print.it("<><mark start>Numbers:<>");
for (int i = 0; i < 100; i++) { print.it(i); }
print.scrollTo("start");
```