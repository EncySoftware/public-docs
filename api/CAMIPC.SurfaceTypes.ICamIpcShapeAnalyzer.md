# <a id="CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer"></a> Interface ICamIpcShapeAnalyzer

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("1F5686EB-1A77-45E6-BBDF-E9AECBAC4410")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcShapeAnalyzer
```

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer_BuildBodyInfo_CAMIPC_SurfaceTypes_ICamIpcFaceList_System_Double_"></a> BuildBodyInfo\(ICamIpcFaceList, double\)

```csharp
ICamIpcShapeBodyInfo BuildBodyInfo(ICamIpcFaceList Faces, double Tolerance)
```

#### Parameters

`Faces` [ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcShapeBodyInfo](CAMIPC.SurfaceTypes.ICamIpcShapeBodyInfo.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer_BuildFaceInfo_CAMIPC_SurfaceTypes_ICamIpcFace_System_Double_"></a> BuildFaceInfo\(ICamIpcFace, double\)

```csharp
ICamIpcShapeFaceInfo BuildFaceInfo(ICamIpcFace Face, double Tolerance)
```

#### Parameters

`Face` [ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcShapeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcShapeFaceInfo.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer_CreateFaceList"></a> CreateFaceList\(\)

```csharp
ICamIpcFaceListBuilder CreateFaceList()
```

#### Returns

 [ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcShapeAnalyzer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

