# <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper"></a> Class ExtensionTypeInfoMainTabHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)

```csharp
public static class ExtensionTypeInfoMainTabHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoMainTabHelper](CAMAPI.DotnetHelper.ExtensionTypeInfoMainTabHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__"></a> GetCaption\(ComWrapper<IExtensionTypeInfoMainTab\>\)

Text on the button of the tab

```csharp
public static string GetCaption(this ComWrapper<IExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__"></a> GetHintText\(ComWrapper<IExtensionTypeInfoMainTab\>\)

Hint of the button of the tab

```csharp
public static string GetHintText(this ComWrapper<IExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__"></a> GetIconPath\(ComWrapper<IExtensionTypeInfoMainTab\>\)

Path to the icon of the button relative to the folder of the library of the extension; empty - no icon

```csharp
public static string GetIconPath(this ComWrapper<IExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_GetOrder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__"></a> GetOrder\(ComWrapper<IExtensionTypeInfoMainTab\>\)

Place of the tab among the main tabs on the scale of [MainTabOrders](CAMAPI.DotnetHelper.MainTabOrders.md)

```csharp
public static int GetOrder(this ComWrapper<IExtensionTypeInfoMainTab> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__System_String_"></a> SetCaption\(ComWrapper<IExtensionTypeInfoMainTab\>, string\)

Set the text on the button of the tab

```csharp
public static void SetCaption(this ComWrapper<IExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetHintText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__System_String_"></a> SetHintText\(ComWrapper<IExtensionTypeInfoMainTab\>, string\)

Set the hint of the button of the tab

```csharp
public static void SetHintText(this ComWrapper<IExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetIconPath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__System_String_"></a> SetIconPath\(ComWrapper<IExtensionTypeInfoMainTab\>, string\)

Set the path to the icon of the button relative to the folder of the library of the extension

```csharp
public static void SetIconPath(this ComWrapper<IExtensionTypeInfoMainTab> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoMainTabHelper_SetOrder_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoMainTab__System_Int32_"></a> SetOrder\(ComWrapper<IExtensionTypeInfoMainTab\>, int\)

Set the place of the tab among the main tabs

```csharp
public static void SetOrder(this ComWrapper<IExtensionTypeInfoMainTab> infoCom, int value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoMainTab](CAMAPI.Extensions.IExtensionTypeInfoMainTab.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

