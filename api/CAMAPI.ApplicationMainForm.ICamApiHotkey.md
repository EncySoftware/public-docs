# <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey"></a> Interface ICamApiHotkey

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[Guid("3F7C1A92-8D4B-4E60-A5F1-2C9B6D0E83A7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiHotkey
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey_Enabled"></a> Enabled

```csharp
bool Enabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey_IsReserved"></a> IsReserved

```csharp
bool IsReserved { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey_OnExecute"></a> OnExecute

```csharp
ICamApiHotkeyOnExecute OnExecute { get; set; }
```

#### Property Value

 [ICamApiHotkeyOnExecute](CAMAPI.ApplicationMainForm.ICamApiHotkeyOnExecute.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkey_Shortcut"></a> Shortcut

```csharp
string Shortcut { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

