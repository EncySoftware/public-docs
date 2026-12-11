# <a id="CAMAPI_TechSolvers_ICamApiPointSnapper"></a> Interface ICamApiPointSnapper

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[Guid("BEF5A15B-ED65-4000-A283-E03F2CBBCD11")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPointSnapper
```

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiPointSnapper_CreateFaceList"></a> CreateFaceList\(\)

```csharp
ICamApiFaceListBuilder CreateFaceList()
```

#### Returns

 [ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)

### <a id="CAMAPI_TechSolvers_ICamApiPointSnapper_CreatePointList"></a> CreatePointList\(\)

```csharp
ICamApiPoint3DList CreatePointList()
```

#### Returns

 [ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)

### <a id="CAMAPI_TechSolvers_ICamApiPointSnapper_FindNearestOnFaces_CAMAPI_SurfaceTypes_ICamApiFaceList_CAMAPI_TechSolvers_ICamApiPoint3DList_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> FindNearestOnFaces\(ICamApiFaceList, ICamApiPoint3DList, double, out TResultStatus\)

```csharp
ICamApiPoint3DList FindNearestOnFaces(ICamApiFaceList Faces, ICamApiPoint3DList MeasuredPoints, double Tolerance, out TResultStatus ResultStatus)
```

#### Parameters

`Faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

`MeasuredPoints` [ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPoint3DList](CAMAPI.TechSolvers.ICamApiPoint3DList.md)

