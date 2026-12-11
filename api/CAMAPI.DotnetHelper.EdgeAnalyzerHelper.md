# <a id="CAMAPI_DotnetHelper_EdgeAnalyzerHelper"></a> Class EdgeAnalyzerHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiEdgeAnalyzer](CAMAPI.TechSolvers.ICamApiEdgeAnalyzer.md)

```csharp
public static class EdgeAnalyzerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeAnalyzerHelper](CAMAPI.DotnetHelper.EdgeAnalyzerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_EdgeAnalyzerHelper_Build_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiEdgeAnalyzer__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_Double_"></a> Build\(ComWrapper<ICamApiEdgeAnalyzer\>, ComWrapper<ICamApiFaceList\>, double\)

Analyze the face set and return per-edge adjacency/type info. Pass ALL faces of a
solid so boundary edges are detected correctly. Throws on error.

```csharp
public static ComWrapper<ICamApiEdgeFaceInfoList> Build(this ComWrapper<ICamApiEdgeAnalyzer> analyzerCom, ComWrapper<ICamApiFaceList> faces, double tolerance)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeAnalyzer](CAMAPI.TechSolvers.ICamApiEdgeAnalyzer.md)\>

`faces` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)\>

### <a id="CAMAPI_DotnetHelper_EdgeAnalyzerHelper_CreateFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiEdgeAnalyzer__"></a> CreateFaceList\(ComWrapper<ICamApiEdgeAnalyzer\>\)

Create an empty mutable face list builder

```csharp
public static ComWrapper<ICamApiFaceListBuilder> CreateFaceList(this ComWrapper<ICamApiEdgeAnalyzer> analyzerCom)
```

#### Parameters

`analyzerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeAnalyzer](CAMAPI.TechSolvers.ICamApiEdgeAnalyzer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_EdgeAnalyzerHelper_GetSingleton"></a> GetSingleton\(\)

Resolves the [ICamApiEdgeAnalyzer](CAMAPI.TechSolvers.ICamApiEdgeAnalyzer.md) singleton extension.
Centralises the singleton lookup so callers do not need a direct reference
to <code>CAMAPI.TechSolvers</code>.

```csharp
public static ComWrapper<ICamApiEdgeAnalyzer> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeAnalyzer](CAMAPI.TechSolvers.ICamApiEdgeAnalyzer.md)\>

