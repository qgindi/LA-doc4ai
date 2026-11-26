# Enum `Au.Types.PrintServerMessageType`

See `Au.Types.PrintServerMessage.Type`.

```csharp
public enum PrintServerMessageType : byte
```

## Fields

### `Clear`

Clear the output window.
Only`Au.Types.PrintServerMessage.Type` is used.

### `Replace`

Replace the text of the last `Au.Types.PrintServerMessage.Mark` range with `Au.Types.PrintServerMessage.Text`.

### `ScrollTo`

Scroll the output window to the start of the last `Au.Types.PrintServerMessage.Mark` range.

### `ScrollToTop`

Scroll the output window to the top.
Only`Au.Types.PrintServerMessage.Type` is used.

### `TaskEvent`

Used internally to log events such as start/end of trigger actions.

### `Write`

Add line to the output window.
All`Au.Types.PrintServerMessage` members can be used.