# <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper"></a> Class HotkeyManagerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)

```csharp
public static class HotkeyManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HotkeyManagerHelper](CAMIPC.DotnetHelper.HotkeyManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_AddShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__System_String_System_String_"></a> AddShortcut\(ComWrapper<ICamIpcHotkeyManager\>, string, string\)

Add a plugin hotkey for the given shortcut (e.g. "Ctrl+Shift+K") and caption.
Throws if the shortcut is already taken. Returns the created binding.

```csharp
public static ComWrapper<ICamIpcHotkey> AddShortcut(this ComWrapper<ICamIpcHotkeyManager> managerCom, string shortcut, string caption)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_EnumerateShortcuts_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__"></a> EnumerateShortcuts\(ComWrapper<ICamIpcHotkeyManager\>\)

Enumerate the (normalized) shortcut text of every registered hotkey.

```csharp
public static IEnumerable<string> EnumerateShortcuts(this ComWrapper<ICamIpcHotkeyManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_FindByShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__System_String_"></a> FindByShortcut\(ComWrapper<ICamIpcHotkeyManager\>, string\)

Hotkey occupying the given shortcut (plugin or reserved native). The returned wrapper
is <code>IsNull</code> when the shortcut is free.

```csharp
public static ComWrapper<ICamIpcHotkey> FindByShortcut(this ComWrapper<ICamIpcHotkeyManager> managerCom, string shortcut)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_GetCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__"></a> GetCount\(ComWrapper<ICamIpcHotkeyManager\>\)

Number of registered hotkeys (plugin plus reserved native).

```csharp
public static int GetCount(this ComWrapper<ICamIpcHotkeyManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_GetHotkey_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__System_Int32_"></a> GetHotkey\(ComWrapper<ICamIpcHotkeyManager\>, int\)

Registered hotkey at the given index (0..Count-1).

```csharp
public static ComWrapper<ICamIpcHotkey> GetHotkey(this ComWrapper<ICamIpcHotkeyManager> managerCom, int index)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

### <a id="CAMIPC_DotnetHelper_HotkeyManagerHelper_RemoveShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkeyManager__System_String_"></a> RemoveShortcut\(ComWrapper<ICamIpcHotkeyManager\>, string\)

Remove a previously added plugin hotkey by its shortcut. Throws for a reserved shortcut.

```csharp
public static void RemoveShortcut(this ComWrapper<ICamIpcHotkeyManager> managerCom, string shortcut)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkeyManager](CAMIPC.ApplicationMainForm.ICamIpcHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

