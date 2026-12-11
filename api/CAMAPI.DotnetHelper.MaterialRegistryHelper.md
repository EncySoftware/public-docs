# <a id="CAMAPI_DotnetHelper_MaterialRegistryHelper"></a> Class MaterialRegistryHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)

```csharp
public static class MaterialRegistryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MaterialRegistryHelper](CAMAPI.DotnetHelper.MaterialRegistryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MaterialRegistryHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialRegistry__"></a> Count\(ComWrapper<ICamApiMaterialRegistry\>\)

Number of installed materials

```csharp
public static int Count(this ComWrapper<ICamApiMaterialRegistry> registryCom)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MaterialRegistryHelper_Find_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialRegistry__System_String_"></a> Find\(ComWrapper<ICamApiMaterialRegistry\>, string\)

Material by its asset id; the wrapper is null when it is not installed

```csharp
public static ComWrapper<ICamApiMaterialAsset> Find(this ComWrapper<ICamApiMaterialRegistry> registryCom, string assetId)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)\>

`assetId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)\>

### <a id="CAMAPI_DotnetHelper_MaterialRegistryHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialRegistry__System_Int32_"></a> GetItem\(ComWrapper<ICamApiMaterialRegistry\>, int\)

Installed material by zero-based index

```csharp
public static ComWrapper<ICamApiMaterialAsset> GetItem(this ComWrapper<ICamApiMaterialRegistry> registryCom, int index)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialRegistry](CAMAPI.ViewPort.ICamApiMaterialRegistry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)\>

