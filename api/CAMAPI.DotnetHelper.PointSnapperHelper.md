# <a id="CAMAPI_DotnetHelper_PointSnapperHelper"></a> Class PointSnapperHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)

```csharp
public static class PointSnapperHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PointSnapperHelper](CAMAPI.DotnetHelper.PointSnapperHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PointSnapperHelper_CreateFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPointSnapper__"></a> CreateFaceList\(ComWrapper<ICamApiPointSnapper\>\)

Create an empty mutable face list builder

```csharp
public static ComWrapper<ICamApiFaceListBuilder> CreateFaceList(this ComWrapper<ICamApiPointSnapper> snapperCom)
```

#### Parameters

`snapperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_PointSnapperHelper_CreatePointList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPointSnapper__"></a> CreatePointList\(ComWrapper<ICamApiPointSnapper\>\)

Create an empty mutable point list

```csharp
public static ComWrapper<ICamApiPoint3DList> CreatePointList(this ComWrapper<ICamApiPointSnapper> snapperCom)
```

#### Parameters

`snapperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

### <a id="CAMAPI_DotnetHelper_PointSnapperHelper_FindNearestOnFaces_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPointSnapper__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPoint3DList__System_Double_"></a> FindNearestOnFaces\(ComWrapper<ICamApiPointSnapper\>, ComWrapper<ICamApiFaceList\>, ComWrapper<ICamApiPoint3DList\>, double\)

For each point in <code class="paramref">measuredPoints</code> find the nearest point on any face
in <code class="paramref">faces</code>. Returns a plain array of the same length where result[i] is
the closest surface position to measuredPoints[i] (correspondence is by index).
Throws on error.

```csharp
public static TST3DPoint[] FindNearestOnFaces(this ComWrapper<ICamApiPointSnapper> snapperCom, ComWrapper<ICamApiFaceList> faces, ComWrapper<ICamApiPoint3DList> measuredPoints, double tolerance)
```

#### Parameters

`snapperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)\>

`faces` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`measuredPoints` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)\[\]

### <a id="CAMAPI_DotnetHelper_PointSnapperHelper_FindNearestOnFacesRaw_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPointSnapper__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiPoint3DList__System_Double_"></a> FindNearestOnFacesRaw\(ComWrapper<ICamApiPointSnapper\>, ComWrapper<ICamApiFaceList\>, ComWrapper<ICamApiPoint3DList\>, double\)

For each point in <code class="paramref">measuredPoints</code> find the nearest point on any face
in <code class="paramref">faces</code>. Returns the result as a COM wrapper — caller owns the lifetime.
result[i] corresponds to measuredPoints[i] (correspondence is by index).
Throws on error.

```csharp
public static ComWrapper<ICamApiPoint3DList> FindNearestOnFacesRaw(this ComWrapper<ICamApiPointSnapper> snapperCom, ComWrapper<ICamApiFaceList> faces, ComWrapper<ICamApiPoint3DList> measuredPoints, double tolerance)
```

#### Parameters

`snapperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)\>

`faces` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`measuredPoints` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)\>

### <a id="CAMAPI_DotnetHelper_PointSnapperHelper_GetSingleton"></a> GetSingleton\(\)

Resolves the [ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md) singleton extension.
Centralises the singleton lookup so callers do not need a direct reference
to <code>CAMAPI.TechSolvers</code>.

```csharp
public static ComWrapper<ICamApiPointSnapper> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPointSnapper](CAMAPI.TechSolvers.ICamApiPointSnapper.md)\>

