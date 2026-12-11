# <a id="CAMAPI_DotnetHelper_FaceModelItemHelper"></a> Class FaceModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiFaceModelItem.md)

```csharp
public static class FaceModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceModelItemHelper](CAMAPI.DotnetHelper.FaceModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceModelItemHelper_AddFaces_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFaceModelItem__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__"></a> AddFaces\(ComWrapper<ICamApiFaceModelItem\>, ComWrapper<ICamApiFaceList\>\)

```csharp
public static void AddFaces(this ComWrapper<ICamApiFaceModelItem> faceModelItemCom, ComWrapper<ICamApiFaceList> faceList)
```

#### Parameters

`faceModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiFaceModelItem.md)\>

`faceList` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

### <a id="CAMAPI_DotnetHelper_FaceModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFaceModelItem__"></a> GetStock\(ComWrapper<ICamApiFaceModelItem\>\)

```csharp
public static double GetStock(this ComWrapper<ICamApiFaceModelItem> faceModelItemCom)
```

#### Parameters

`faceModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiFaceModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_FaceModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiFaceModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiFaceModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiFaceModelItem> faceModelItemCom, double value)
```

#### Parameters

`faceModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceModelItem](CAMAPI.ModelFormerTypes.ICamApiFaceModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

