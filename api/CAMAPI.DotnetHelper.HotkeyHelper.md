# <a id="CAMAPI_DotnetHelper_HotkeyHelper"></a> Class HotkeyHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)

```csharp
public static class HotkeyHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[HotkeyHelper](CAMAPI.DotnetHelper.HotkeyHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__"></a> GetCaption\(ComWrapper<ICamApiHotkey\>\)

Human-readable label of the binding.

```csharp
public static string GetCaption(this ComWrapper<ICamApiHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_GetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__"></a> GetEnabled\(ComWrapper<ICamApiHotkey\>\)

Whether the binding is dispatched when its shortcut is pressed.

```csharp
public static bool GetEnabled(this ComWrapper<ICamApiHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_IsReserved_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__"></a> IsReserved\(ComWrapper<ICamApiHotkey\>\)

True for a host-reserved binding harvested from a native application shortcut.

```csharp
public static bool IsReserved(this ComWrapper<ICamApiHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__System_String_"></a> SetCaption\(ComWrapper<ICamApiHotkey\>, string\)

Set the human-readable label of the binding.

```csharp
public static void SetCaption(this ComWrapper<ICamApiHotkey> hotkeyCom, string caption)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_SetEnabled_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__System_Boolean_"></a> SetEnabled\(ComWrapper<ICamApiHotkey\>, bool\)

Enable or disable dispatching of the binding.

```csharp
public static void SetEnabled(this ComWrapper<ICamApiHotkey> hotkeyCom, bool enabled)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_SetOnExecute_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__CAMAPI_ApplicationMainForm_ICamApiHotkeyOnExecute_"></a> SetOnExecute\(ComWrapper<ICamApiHotkey\>, ICamApiHotkeyOnExecute\)

Assign the handler fired when the shortcut is pressed.

```csharp
public static void SetOnExecute(this ComWrapper<ICamApiHotkey> hotkeyCom, ICamApiHotkeyOnExecute handler)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

`handler` [ICamApiHotkeyOnExecute](CAMAPI.ApplicationMainForm.ICamApiHotkeyOnExecute.md)

### <a id="CAMAPI_DotnetHelper_HotkeyHelper_Shortcut_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiHotkey__"></a> Shortcut\(ComWrapper<ICamApiHotkey\>\)

Key chord in Delphi text form (e.g. "Ctrl+Shift+K").

```csharp
public static string Shortcut(this ComWrapper<ICamApiHotkey> hotkeyCom)
```

#### Parameters

`hotkeyCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiHotkey](CAMAPI.ApplicationMainForm.ICamApiHotkey.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

