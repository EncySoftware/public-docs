# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper"></a> Class ExtensionTypeInfoUtilityHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)

```csharp
public static class ExtensionTypeInfoUtilityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoUtilityHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoUtilityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetAutoRun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__"></a> GetAutoRun\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>\)

The utility runs when CAM starts, unless the library or the utility is disabled

```csharp
public static bool GetAutoRun(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__"></a> GetCaption\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>\)

Text on utility button

```csharp
public static string GetCaption(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__"></a> GetHintText\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>\)

Hint on utility button

```csharp
public static string GetHintText(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__"></a> GetIconPath\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>\)

Path to icon of utility

```csharp
public static string GetIconPath(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetLoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__"></a> GetLoaderExtensionIdent\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>\)

Identifier of the utility runner, which executes the utility

```csharp
public static string GetLoaderExtensionIdent(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetAutoRun_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__System_Boolean_"></a> SetAutoRun\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>, bool\)

Set whether the utility runs when CAM starts

```csharp
public static void SetAutoRun(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom, bool value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__System_String_"></a> SetCaption\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>, string\)

Set text on utility button

```csharp
public static void SetCaption(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__System_String_"></a> SetHintText\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>, string\)

Set hint on utility button

```csharp
public static void SetHintText(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__System_String_"></a> SetIconPath\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>, string\)

Set path to icon of utility

```csharp
public static void SetIconPath(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetLoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoUtility__System_String_"></a> SetLoaderExtensionIdent\(ComWrapper<ICamIpcExtensionTypeInfoUtility\>, string\)

Set identifier of the utility runner, which executes the utility

```csharp
public static void SetLoaderExtensionIdent(this ComWrapper<ICamIpcExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

