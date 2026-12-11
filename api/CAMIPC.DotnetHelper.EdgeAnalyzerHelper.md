# <a id="CAMIPC_DotnetHelper_EdgeAnalyzerHelper"></a> Class EdgeAnalyzerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcEdgeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcEdgeAnalyzer.md)

```csharp
public static class EdgeAnalyzerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeAnalyzerHelper](CAMIPC.DotnetHelper.EdgeAnalyzerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_EdgeAnalyzerHelper_Build_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceList__System_Double_"></a> Build\(ComWrapper<ICamIpcEdgeAnalyzer\>, ComWrapper<ICamIpcFaceList\>, double\)

Analyze the face set and return per-edge adjacency/type info. Pass ALL faces of a
solid so boundary edges are detected correctly.

```csharp
public static ComWrapper<ICamIpcEdgeFaceInfoList> Build(this ComWrapper<ICamIpcEdgeAnalyzer> analyzerCom, ComWrapper<ICamIpcFaceList> facesCom, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcEdgeAnalyzer.md)\>

`facesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)\>

### <a id="CAMIPC_DotnetHelper_EdgeAnalyzerHelper_CreateFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer__"></a> CreateFaceList\(ComWrapper<ICamIpcEdgeAnalyzer\>\)

Create an empty face list builder

```csharp
public static ComWrapper<ICamIpcFaceListBuilder> CreateFaceList(this ComWrapper<ICamIpcEdgeAnalyzer> analyzerCom)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcEdgeAnalyzer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)\>

### <a id="CAMIPC_DotnetHelper_EdgeAnalyzerHelper_GetSingleton_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Application_ICamIpcApplication__"></a> GetSingleton\(ComWrapper<ICamIpcApplication\>\)

Return the shared edge analyzer singleton

```csharp
public static ComWrapper<ICamIpcEdgeAnalyzer> GetSingleton(this ComWrapper<ICamIpcApplication> app)
```

#### Parameters

`app` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeAnalyzer](CAMIPC.SurfaceTypes.ICamIpcEdgeAnalyzer.md)\>

