# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper"></a> Class ExtensionTypeInfoMainTabHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)

```csharp
public static class ExtensionTypeInfoMainTabHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoMainTabHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoMainTabHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__"></a> GetCaption\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>\)

Text on the button of the tab

```csharp
public static string GetCaption(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__"></a> GetHintText\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>\)

Hint of the button of the tab

```csharp
public static string GetHintText(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__"></a> GetIconPath\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>\)

Path to the icon of the button relative to the folder of the library of the extension

```csharp
public static string GetIconPath(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetOrder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__"></a> GetOrder\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>\)

Place of the tab among the main tabs

```csharp
public static int GetOrder(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__System_String_"></a> SetCaption\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>, string\)

Set the text on the button of the tab

```csharp
public static void SetCaption(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__System_String_"></a> SetHintText\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>, string\)

Set the hint of the button of the tab

```csharp
public static void SetHintText(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__System_String_"></a> SetIconPath\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>, string\)

Set the path to the icon of the button relative to the folder of the library of the extension

```csharp
public static void SetIconPath(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetOrder_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoMainTab__System_Int32_"></a> SetOrder\(ComWrapper<ICamIpcExtensionTypeInfoMainTab\>, int\)

Set the place of the tab among the main tabs

```csharp
public static void SetOrder(this ComWrapper<ICamIpcExtensionTypeInfoMainTab> infoCom, int value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

