# <a id="CAMAPI_DotnetHelper_MaterialAssetHelper"></a> Class MaterialAssetHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)

```csharp
public static class MaterialAssetHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MaterialAssetHelper](CAMAPI.DotnetHelper.MaterialAssetHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MaterialAssetHelper_AssetID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialAsset__"></a> AssetID\(ComWrapper<ICamApiMaterialAsset\>\)

Identifier as written in files, always vendor-qualified: 'core/gunmetal'

```csharp
public static string AssetID(this ComWrapper<ICamApiMaterialAsset> assetCom)
```

#### Parameters

`assetCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MaterialAssetHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMaterialAsset__"></a> Caption\(ComWrapper<ICamApiMaterialAsset\>\)

Human-readable name for lists and dialogs

```csharp
public static string Caption(this ComWrapper<ICamApiMaterialAsset> assetCom)
```

#### Parameters

`assetCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMaterialAsset](CAMAPI.ViewPort.ICamApiMaterialAsset.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

