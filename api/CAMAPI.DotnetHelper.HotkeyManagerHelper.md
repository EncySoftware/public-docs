# <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper"></a> Class HotkeyManagerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)

```csharp
public static class HotkeyManagerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HotkeyManagerHelper](CAMAPI.DotnetHelper.HotkeyManagerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_AddShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__"></a> AddShortcut\(ComWrapper<ICamApiHotkeyManager\>, ComWrapper<ICamApiHotkey\>\)

Register a hotkey created by [CreateHotkey(ComWrapper\<ICamApiHotkeyManager\>, string)](CAMAPI.DotnetHelper.HotkeyManagerHelper.md#CAMAPI_DotnetHelper_HotkeyManagerHelper_CreateHotkey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__System_String_). Throws if its shortcut is taken.

```csharp
public static void AddShortcut(this ComWrapper<ICamApiHotkeyManager> managerCom, ComWrapper<ICamApiHotkey> hotkeyCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__"></a> Count\(ComWrapper<ICamApiHotkeyManager\>\)

Number of registered hotkeys (plugin plus reserved native).

```csharp
public static int Count(this ComWrapper<ICamApiHotkeyManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_CreateHotkey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__System_String_"></a> CreateHotkey\(ComWrapper<ICamApiHotkeyManager\>, string\)

Create a detached hotkey bound to the given shortcut (e.g. "Ctrl+Shift+K").
Set caption/handler on it, then pass it to [AddShortcut(ComWrapper\<ICamApiHotkeyManager\>, ComWrapper\<ICamApiHotkey\>)](CAMAPI.DotnetHelper.HotkeyManagerHelper.md#CAMAPI_DotnetHelper_HotkeyManagerHelper_AddShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__).

```csharp
public static ComWrapper<ICamApiHotkey> CreateHotkey(this ComWrapper<ICamApiHotkeyManager> managerCom, string shortcut)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_EnumerateShortcuts_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__"></a> EnumerateShortcuts\(ComWrapper<ICamApiHotkeyManager\>\)

Enumerate the (normalized) shortcut text of every registered hotkey.

```csharp
public static IEnumerable<string> EnumerateShortcuts(this ComWrapper<ICamApiHotkeyManager> managerCom)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_FindByShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__System_String_"></a> FindByShortcut\(ComWrapper<ICamApiHotkeyManager\>, string\)

Hotkey occupying the given shortcut (plugin or reserved native). The returned wrapper
is <code>IsNull</code> when the shortcut is free.

```csharp
public static ComWrapper<ICamApiHotkey> FindByShortcut(this ComWrapper<ICamApiHotkeyManager> managerCom, string shortcut)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_GetHotkey_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__System_Int32_"></a> GetHotkey\(ComWrapper<ICamApiHotkeyManager\>, int\)

Registered hotkey at the given index (0..Count-1).

```csharp
public static ComWrapper<ICamApiHotkey> GetHotkey(this ComWrapper<ICamApiHotkeyManager> managerCom, int index)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

### <a id="CAMAPI_DotnetHelper_HotkeyManagerHelper_RemoveShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkeyManager__System_String_"></a> RemoveShortcut\(ComWrapper<ICamApiHotkeyManager\>, string\)

Remove a previously added plugin hotkey by its shortcut. Throws for a reserved shortcut.

```csharp
public static void RemoveShortcut(this ComWrapper<ICamApiHotkeyManager> managerCom, string shortcut)
```

#### Parameters

`managerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkeyManager](CAMAPI.ApplicationMainForm.ICamApiHotkeyManager.md)\>

`shortcut` [string](https://learn.microsoft.com/dotnet/api/system.string)

