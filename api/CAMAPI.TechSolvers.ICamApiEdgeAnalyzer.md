# <a id="CAMAPI_TechSolvers_ICamApiEdgeAnalyzer"></a> Interface ICamApiEdgeAnalyzer

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[Guid("14B1DB3C-D146-4795-ACC7-637C193B6061")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiEdgeAnalyzer
```

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiEdgeAnalyzer_Build_CAMAPI_SurfaceTypes_ICamApiFaceList_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Build\(ICamApiFaceList, double, out TResultStatus\)

```csharp
ICamApiEdgeFaceInfoList Build(ICamApiFaceList Faces, double Tolerance, out TResultStatus ResultStatus)
```

#### Parameters

`Faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)

### <a id="CAMAPI_TechSolvers_ICamApiEdgeAnalyzer_CreateFaceList"></a> CreateFaceList\(\)

```csharp
ICamApiFaceListBuilder CreateFaceList()
```

#### Returns

 [ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)

