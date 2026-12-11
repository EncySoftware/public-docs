# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper"></a> Class ExtensionTypeInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

```csharp
public static class ExtensionTypeInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_AsGeomCLDataConverter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AsGeomCLDataConverter\(ComWrapper<IIpcExtensionTypeInfo\>\)

Fields of a converter of CLData; null wrapper when the description is of another group

```csharp
public static ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter> AsGeomCLDataConverter(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_AsMainTab_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AsMainTab\(ComWrapper<IIpcExtensionTypeInfo\>\)

Fields of an extension of the main_tab group; null wrapper when the description is of another group

```csharp
public static ComWrapper<ICamIpcExtensionTypeInfoMainTab> AsMainTab(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoMainTab](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoMainTab.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_AsModelFormerItems_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AsModelFormerItems\(ComWrapper<IIpcExtensionTypeInfo\>\)

Fields of an extension of the model_former_items group; null wrapper when the description is of another group

```csharp
public static ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> AsModelFormerItems(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_AsUtility_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AsUtility\(ComWrapper<IIpcExtensionTypeInfo\>\)

Fields of a utility; null wrapper when the description is of another group

```csharp
public static ComWrapper<ICamIpcExtensionTypeInfoUtility> AsUtility(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtility](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtility.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_AsUtilityRunner_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> AsUtilityRunner\(ComWrapper<IIpcExtensionTypeInfo\>\)

Fields of a utility runner; null wrapper when the description is of another group

```csharp
public static ComWrapper<ICamIpcExtensionTypeInfoUtilityRunner> AsUtilityRunner(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoUtilityRunner](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoUtilityRunner.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetGroup\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the group of an extension type

```csharp
public static string GetGroup(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetId\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the ID of an extension type

```csharp
public static string GetId(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetMaxApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetMaxApiVersion\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the maximum API version of an extension type

```csharp
public static string GetMaxApiVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetMinApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetMinApiVersion\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the minimum API version of an extension type

```csharp
public static string GetMinApiVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetName\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the name of an extension type

```csharp
public static string GetName(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_GetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__"></a> GetVersion\(ComWrapper<IIpcExtensionTypeInfo\>\)

Returns the version of an extension type

```csharp
public static string GetVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetGroup_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetGroup\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the group of an extension type

```csharp
public static void SetGroup(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetId\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the ID of an extension type

```csharp
public static void SetId(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetMaxApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetMaxApiVersion\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the maximum API version of an extension type

```csharp
public static void SetMaxApiVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetMinApiVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetMinApiVersion\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the minimum API version of an extension type

```csharp
public static void SetMinApiVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetName\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the name of an extension type

```csharp
public static void SetName(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoHelper_SetVersion_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo__System_String_"></a> SetVersion\(ComWrapper<IIpcExtensionTypeInfo\>, string\)

Sets the version of an extension type

```csharp
public static void SetVersion(this ComWrapper<IIpcExtensionTypeInfo> typeInfoCom, string value)
```

#### Parameters

`typeInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

