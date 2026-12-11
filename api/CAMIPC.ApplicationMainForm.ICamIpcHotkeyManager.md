# <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager"></a> Interface ICamIpcHotkeyManager

Namespace: [CAMIPC.ApplicationMainForm](CAMIPC.ApplicationMainForm.md)  
Assembly: CAMIPC.ApplicationMainForm.dll  

```csharp
[Guid("3D5C9E28-71A4-4B60-9F83-6E0A2C8B7D15")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcHotkeyManager
```

## Methods

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager_AddShortcut_System_String_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddShortcut\(string, string, ref TExecuteContext\)

```csharp
ICamIpcHotkey AddShortcut(string Shortcut, string Caption, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager_FindByShortcut_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindByShortcut\(string, ref TExecuteContext\)

```csharp
ICamIpcHotkey FindByShortcut(string Shortcut, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager_GetHotkey_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetHotkey\(int, ref TExecuteContext\)

```csharp
ICamIpcHotkey GetHotkey(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)

### <a id="CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager_RemoveShortcut_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveShortcut\(string, ref TExecuteContext\)

```csharp
void RemoveShortcut(string Shortcut, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

