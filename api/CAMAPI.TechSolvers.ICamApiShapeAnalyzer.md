# <a id="CAMAPI_TechSolvers_ICamApiShapeAnalyzer"></a> Interface ICamApiShapeAnalyzer

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[Guid("3F9B793B-53FD-4467-ADBC-BFD6BFC6910A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiShapeAnalyzer
```

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiShapeAnalyzer_BuildBodyInfo_CAMAPI_SurfaceTypes_ICamApiFaceList_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> BuildBodyInfo\(ICamApiFaceList, double, out TResultStatus\)

```csharp
ICamApiShapeBodyInfo BuildBodyInfo(ICamApiFaceList Faces, double Tolerance, out TResultStatus ResultStatus)
```

#### Parameters

`Faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiShapeBodyInfo](CAMAPI.SurfaceTypes.ICamApiShapeBodyInfo.md)

### <a id="CAMAPI_TechSolvers_ICamApiShapeAnalyzer_BuildFaceInfo_CAMAPI_SurfaceTypes_ICamApiFace_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> BuildFaceInfo\(ICamApiFace, double, out TResultStatus\)

```csharp
ICamApiShapeFaceInfo BuildFaceInfo(ICamApiFace Face, double Tolerance, out TResultStatus ResultStatus)
```

#### Parameters

`Face` [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiShapeFaceInfo](CAMAPI.SurfaceTypes.ICamApiShapeFaceInfo.md)

### <a id="CAMAPI_TechSolvers_ICamApiShapeAnalyzer_CreateFaceList"></a> CreateFaceList\(\)

```csharp
ICamApiFaceListBuilder CreateFaceList()
```

#### Returns

 [ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)

