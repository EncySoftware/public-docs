# <a id="CAMAPI_DotnetHelper_ShapeAnalyzerHelper"></a> Class ShapeAnalyzerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md) — the calculator that produces
shape descriptors (numeric form characteristics of a face or a body) for shape
recognition and AI classification

```csharp
public static class ShapeAnalyzerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeAnalyzerHelper](CAMAPI.DotnetHelper.ShapeAnalyzerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ShapeAnalyzerHelper_BuildBodyInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiShapeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_Double_"></a> BuildBodyInfo\(ComWrapper<ICamApiShapeAnalyzer\>, ComWrapper<ICamApiFaceList\>, double\)

Compute the level-1 shape descriptor of a face set. Pass ALL faces of a solid so
closedness and edge statistics are detected correctly. Throws on error.

```csharp
public static ComWrapper<ICamApiShapeBodyInfo> BuildBodyInfo(this ComWrapper<ICamApiShapeAnalyzer> analyzerCom, ComWrapper<ICamApiFaceList> faces, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md)\>

`faces` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ShapeAnalyzerHelper_BuildFaceInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiShapeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__System_Double_"></a> BuildFaceInfo\(ComWrapper<ICamApiShapeAnalyzer\>, ComWrapper<ICamApiFace\>, double\)

Compute the level-1 shape descriptor of one face. Throws on error.
Describes the form of a single face as part of the recognition feature schema — relations
between faces (shared edges, intersections) come from the topology analyzers instead,
e.g. ICamApiEdgeAnalyzer.

```csharp
public static ComWrapper<ICamApiShapeFaceInfo> BuildFaceInfo(this ComWrapper<ICamApiShapeAnalyzer> analyzerCom, ComWrapper<ICamApiFace> face, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md)\>

`face` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)\>

### <a id="CAMAPI_DotnetHelper_ShapeAnalyzerHelper_CreateFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiShapeAnalyzer__"></a> CreateFaceList\(ComWrapper<ICamApiShapeAnalyzer\>\)

Create an empty mutable face list builder

```csharp
public static ComWrapper<ICamApiFaceListBuilder> CreateFaceList(this ComWrapper<ICamApiShapeAnalyzer> analyzerCom)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_ShapeAnalyzerHelper_GetSingleton"></a> GetSingleton\(\)

Resolves the [ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md) singleton extension.
Centralises the singleton lookup so callers do not need a direct reference
to <code>CAMAPI.TechSolvers</code>.

```csharp
public static ComWrapper<ICamApiShapeAnalyzer> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiShapeAnalyzer](CAMAPI.TechSolvers.ICamApiShapeAnalyzer.md)\>

