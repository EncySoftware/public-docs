# <a id="CAMIPC_DotnetHelper_ShapeAnalyzerHelper"></a> Class ShapeAnalyzerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md) — the calculator that produces
shape descriptors (numeric form characteristics of a face or a body) for shape
recognition and AI classification

```csharp
public static class ShapeAnalyzerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ShapeAnalyzerHelper](CAMIPC.DotnetHelper.ShapeAnalyzerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ShapeAnalyzerHelper_BuildBodyInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceList__System_Double_"></a> BuildBodyInfo\(ComWrapper<ICamIpcShapeAnalyzer\>, ComWrapper<ICamIpcFaceList\>, double\)

Compute the level-1 shape descriptor of a face set. Pass ALL faces of a solid so
closedness and edge statistics are detected correctly.

```csharp
public static ComWrapper<ICamIpcShapeBodyInfo> BuildBodyInfo(this ComWrapper<ICamIpcShapeAnalyzer> analyzerCom, ComWrapper<ICamIpcFaceList> facesCom, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md)\>

`facesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ShapeAnalyzerHelper_BuildFaceInfo_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__System_Double_"></a> BuildFaceInfo\(ComWrapper<ICamIpcShapeAnalyzer\>, ComWrapper<ICamIpcFace\>, double\)

Compute the level-1 shape descriptor of one face.
Describes the form of a single face as part of the recognition feature schema — relations
between faces (shared edges, intersections) come from the topology analyzers instead,
e.g. ICamIpcEdgeAnalyzer

```csharp
public static ComWrapper<ICamIpcShapeFaceInfo> BuildFaceInfo(this ComWrapper<ICamIpcShapeAnalyzer> analyzerCom, ComWrapper<ICamIpcFace> faceCom, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)\>

### <a id="CAMIPC_DotnetHelper_ShapeAnalyzerHelper_CreateFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer__"></a> CreateFaceList\(ComWrapper<ICamIpcShapeAnalyzer\>\)

Create an empty face list builder

```csharp
public static ComWrapper<ICamIpcFaceListBuilder> CreateFaceList(this ComWrapper<ICamIpcShapeAnalyzer> analyzerCom)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_ShapeAnalyzerHelper_GetSingleton_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetSingleton\(ComWrapper<ICamIpcApplication\>\)

Return the shared shape analyzer singleton

```csharp
public static ComWrapper<ICamIpcShapeAnalyzer> GetSingleton(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcShapeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcShapeAnalyzer.md)\>

