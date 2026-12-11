# <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper"></a> Class MaterialRegistryHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md) and [ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)

```csharp
public static class MaterialRegistryHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MaterialRegistryHelper](CAMIPC.DotnetHelper.MaterialRegistryHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper_AssetID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcMaterialAsset__"></a> AssetID\(ComWrapper<ICamIpcMaterialAsset\>\)

Identifier as written in files, always vendor-qualified: 'core/gunmetal'

```csharp
public static string AssetID(this ComWrapper<ICamIpcMaterialAsset> assetCom)
```

#### Parameters

`assetCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcMaterialAsset__"></a> Caption\(ComWrapper<ICamIpcMaterialAsset\>\)

Human-readable name for lists and dialogs (localized for the built-in set)

```csharp
public static string Caption(this ComWrapper<ICamIpcMaterialAsset> assetCom)
```

#### Parameters

`assetCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcMaterialRegistry__"></a> Count\(ComWrapper<ICamIpcMaterialRegistry\>\)

Number of installed materials. Placeholders for missing packs are not counted.

```csharp
public static int Count(this ComWrapper<ICamIpcMaterialRegistry> registryCom)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper_Find_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcMaterialRegistry__System_String_"></a> Find\(ComWrapper<ICamIpcMaterialRegistry\>, string\)

Material by its asset id; IsNull when that material is not installed here.
Assigning an id that is not installed still succeeds - the object keeps the id
and is drawn with default shading.

```csharp
public static ComWrapper<ICamIpcMaterialAsset> Find(this ComWrapper<ICamIpcMaterialRegistry> registryCom, string assetID)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md)\>

`assetID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)\>

### <a id="CAMIPC_DotnetHelper_MaterialRegistryHelper_GetItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcMaterialRegistry__System_Int32_"></a> GetItem\(ComWrapper<ICamIpcMaterialRegistry\>, int\)

Installed material by zero-based index; IsNull when the index is out of range

```csharp
public static ComWrapper<ICamIpcMaterialAsset> GetItem(this ComWrapper<ICamIpcMaterialRegistry> registryCom, int index)
```

#### Parameters

`registryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialRegistry](CAMIPC.Application.ICamIpcMaterialRegistry.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)\>

