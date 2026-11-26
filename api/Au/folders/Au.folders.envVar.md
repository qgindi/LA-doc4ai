# Method `Au.folders.envVar`

Gets the value of an environment variable in current process.

```csharp
public static FolderPath envVar(string envVar)
```

##### Parameters

- *envVar*  (`string`)

##### Returns

`Au.Types.FolderPath`

`null` if variable not found.

### See Also

`System.Environment.GetEnvironmentVariable`

`System.Environment.SetEnvironmentVariable`

`Au.More.Path2.Expand`