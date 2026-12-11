# <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper"></a> Class ExtensionTypeInfoGeomCLDataConverterHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)

```csharp
public static class ExtensionTypeInfoGeomCLDataConverterHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoGeomCLDataConverterHelper](CAMAPI.DotnetHelper.ExtensionTypeInfoGeomCLDataConverterHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_GetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter__"></a> GetFilterType\(ComWrapper<IExtensionTypeInfoGeomCLDataConverter\>\)

Type of filter: all or exact

```csharp
public static string GetFilterType(this ComWrapper<IExtensionTypeInfoGeomCLDataConverter> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_GetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter__"></a> GetOperationTypes\(ComWrapper<IExtensionTypeInfoGeomCLDataConverter\>\)

Copy of the list of operation types, which the converter is applied to

```csharp
public static ComWrapper<IListString> GetOperationTypes(this ComWrapper<IExtensionTypeInfoGeomCLDataConverter> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_SetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter__System_String_"></a> SetFilterType\(ComWrapper<IExtensionTypeInfoGeomCLDataConverter\>, string\)

Set type of filter: all or exact

```csharp
public static void SetFilterType(this ComWrapper<IExtensionTypeInfoGeomCLDataConverter> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeInfoGeomCLDataConverterHelper_SetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeInfoGeomCLDataConverter__System_Collections_Generic_IEnumerable_System_String__"></a> SetOperationTypes\(ComWrapper<IExtensionTypeInfoGeomCLDataConverter\>, IEnumerable<string\>\)

Set the list of operation types, which the converter is applied to

```csharp
public static void SetOperationTypes(this ComWrapper<IExtensionTypeInfoGeomCLDataConverter> infoCom, IEnumerable<string> operationTypes)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeInfoGeomCLDataConverter](CAMAPI.Extensions.IExtensionTypeInfoGeomCLDataConverter.md)\>

`operationTypes` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

