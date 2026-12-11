# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper"></a> Class ExtensionTypeInfoGeomCLDataConverterHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)

```csharp
public static class ExtensionTypeInfoGeomCLDataConverterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoGeomCLDataConverterHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoGeomCLDataConverterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_GetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoGeomCLDataConverter__"></a> GetFilterType\(ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter\>\)

Type of filter: all or exact

```csharp
public static string GetFilterType(this ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_GetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoGeomCLDataConverter__"></a> GetOperationTypes\(ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter\>\)

Copy of the list of operation types, which the converter is applied to

```csharp
public static ComWrapper<IListString> GetOperationTypes(this ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_SetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoGeomCLDataConverter__System_String_"></a> SetFilterType\(ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter\>, string\)

Set type of filter: all or exact

```csharp
public static void SetFilterType(this ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_SetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoGeomCLDataConverter__System_Collections_Generic_IEnumerable_System_String__"></a> SetOperationTypes\(ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter\>, IEnumerable<string\>\)

Set the list of operation types, which the converter is applied to

```csharp
public static void SetOperationTypes(this ComWrapper<ICamIpcExtensionTypeInfoGeomCLDataConverter> infoCom, IEnumerable<string> operationTypes)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoGeomCLDataConverter](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoGeomCLDataConverter.md)\>

`operationTypes` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

