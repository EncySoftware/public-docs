# <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager"></a> Interface ICamApiHotkeyManager

Namespace: [CAMAPI.ApplicationMainForm](CAMAPI.ApplicationMainForm.md)  
Assembly: CAMAPI.ApplicationMainForm.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B8F24D07-5E91-4A3C-8D16-2F9E0C7A5B34")]
public interface ICamApiHotkeyManager
```

## Properties

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_Hotkey_System_Int32_"></a> Hotkey\[int\]

```csharp
ICamApiHotkey Hotkey[int Index] { get; }
```

#### Property Value

 [ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)

## Methods

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_AddShortcut_CAMAPI_ApplicationMainForm_ICamApiHotkey_CAMAPI_ResultStatus_TResultStatus__"></a> AddShortcut\(ICamApiHotkey, out TResultStatus\)

```csharp
void AddShortcut(ICamApiHotkey Hotkey, out TResultStatus ResultStatus)
```

#### Parameters

`Hotkey` [ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_CreateHotkey_System_String_"></a> CreateHotkey\(string\)

```csharp
ICamApiHotkey CreateHotkey(string Shortcut)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_FindByShortcut_System_String_"></a> FindByShortcut\(string\)

```csharp
ICamApiHotkey FindByShortcut(string Shortcut)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)

### <a id="CAMAPI_ApplicationMainForm_ICamApiHotkeyManager_RemoveShortcut_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> RemoveShortcut\(string, out TResultStatus\)

```csharp
void RemoveShortcut(string Shortcut, out TResultStatus ResultStatus)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

