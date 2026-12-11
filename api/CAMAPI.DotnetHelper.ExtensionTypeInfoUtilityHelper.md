# <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper"></a> Class ExtensionTypeInfoUtilityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)

```csharp
public static class ExtensionTypeInfoUtilityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoUtilityHelper](CAMAPI.DotnetHelper.ExtensionTypeInfoUtilityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetAutoRun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__"></a> GetAutoRun\(ComWrapper<IExtensionTypeInfoUtility\>\)

The utility runs when CAM starts, unless the library or the utility is disabled

```csharp
public static bool GetAutoRun(this ComWrapper<IExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__"></a> GetCaption\(ComWrapper<IExtensionTypeInfoUtility\>\)

Text on utility button

```csharp
public static string GetCaption(this ComWrapper<IExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__"></a> GetHintText\(ComWrapper<IExtensionTypeInfoUtility\>\)

Hint on utility button

```csharp
public static string GetHintText(this ComWrapper<IExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__"></a> GetIconPath\(ComWrapper<IExtensionTypeInfoUtility\>\)

Path to icon of utility

```csharp
public static string GetIconPath(this ComWrapper<IExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_GetLoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__"></a> GetLoaderExtensionIdent\(ComWrapper<IExtensionTypeInfoUtility\>\)

Identifier of the utility runner, which executes the utility

```csharp
public static string GetLoaderExtensionIdent(this ComWrapper<IExtensionTypeInfoUtility> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetAutoRun_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__System_Boolean_"></a> SetAutoRun\(ComWrapper<IExtensionTypeInfoUtility\>, bool\)

Set whether the utility runs when CAM starts

```csharp
public static void SetAutoRun(this ComWrapper<IExtensionTypeInfoUtility> infoCom, bool value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__System_String_"></a> SetCaption\(ComWrapper<IExtensionTypeInfoUtility\>, string\)

Set text on utility button

```csharp
public static void SetCaption(this ComWrapper<IExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__System_String_"></a> SetHintText\(ComWrapper<IExtensionTypeInfoUtility\>, string\)

Set hint on utility button

```csharp
public static void SetHintText(this ComWrapper<IExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__System_String_"></a> SetIconPath\(ComWrapper<IExtensionTypeInfoUtility\>, string\)

Set path to icon of utility

```csharp
public static void SetIconPath(this ComWrapper<IExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoUtilityHelper_SetLoaderExtensionIdent_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoUtility__System_String_"></a> SetLoaderExtensionIdent\(ComWrapper<IExtensionTypeInfoUtility\>, string\)

Set identifier of the utility runner, which executes the utility

```csharp
public static void SetLoaderExtensionIdent(this ComWrapper<IExtensionTypeInfoUtility> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoUtility](CAMAPI.Extensions.IExtensionTypeInfoUtility.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

