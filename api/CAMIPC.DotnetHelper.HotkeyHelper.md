# <a id="CAMIPC_DotnetHelper_HotkeyHelper"></a> Class HotkeyHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)

```csharp
public static class HotkeyHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HotkeyHelper](CAMIPC.DotnetHelper.HotkeyHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__"></a> GetCaption\(ComWrapper<ICamIpcHotkey\>\)

Human-readable label of the binding.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_GetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__"></a> GetEnabled\(ComWrapper<ICamIpcHotkey\>\)

Whether the binding is dispatched when its shortcut is pressed.

```csharp
public static bool GetEnabled(this ComWrapper<ICamIpcHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_GetShortcut_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__"></a> GetShortcut\(ComWrapper<ICamIpcHotkey\>\)

Key chord in Delphi text form (e.g. "Ctrl+Shift+K").

```csharp
public static string GetShortcut(this ComWrapper<ICamIpcHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_IsReserved_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__"></a> IsReserved\(ComWrapper<ICamIpcHotkey\>\)

True for a host-reserved binding harvested from a native application shortcut.

```csharp
public static bool IsReserved(this ComWrapper<ICamIpcHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__System_String_"></a> SetCaption\(ComWrapper<ICamIpcHotkey\>, string\)

Set the human-readable label of the binding.

```csharp
public static void SetCaption(this ComWrapper<ICamIpcHotkey> hotkeyCom, string caption)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_HotkeyHelper_SetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcHotkey__System_Boolean_"></a> SetEnabled\(ComWrapper<ICamIpcHotkey\>, bool\)

Enable or disable dispatching of the binding.

```csharp
public static void SetEnabled(this ComWrapper<ICamIpcHotkey> hotkeyCom, bool enabled)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcHotkey](CAMIPC.ApplicationMainForm.ICamIpcHotkey.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

