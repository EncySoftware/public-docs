# <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer"></a> Interface ICamIpcEdgeAnalyzer

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[Guid("3E8B7D25-AF46-4C93-B2A1-8C4D0E6F7B13")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcEdgeAnalyzer
```

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer_Build_CAMIPC_SurfaceTypes_ICamIpcFaceList_System_Double_"></a> Build\(ICamIpcFaceList, double\)

```csharp
ICamIpcEdgeFaceInfoList Build(ICamIpcFaceList Faces, double Tolerance)
```

#### Parameters

`Faces` [ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer_CreateFaceList"></a> CreateFaceList\(\)

```csharp
ICamIpcFaceListBuilder CreateFaceList()
```

#### Returns

 [ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcEdgeAnalyzer_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

