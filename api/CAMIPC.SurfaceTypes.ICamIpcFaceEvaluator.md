# <a id="CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator"></a> Interface ICamIpcFaceEvaluator

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7C0D5B1E-93A4-4E6F-B8D2-5A1F6E3C9B74")]
public interface ICamIpcFaceEvaluator
```

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator_FindNearestPoint_STTypes_TST3DPoint_System_Double_STTypes_TST2DPoint__"></a> FindNearestPoint\(TST3DPoint, double, out TST2DPoint\)

```csharp
bool FindNearestPoint(TST3DPoint Point, double Tol, out TST2DPoint UV)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`UV` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcFaceEvaluator_GetNormalAt_STTypes_TST2DPoint_"></a> GetNormalAt\(TST2DPoint\)

```csharp
TST3DPoint GetNormalAt(TST2DPoint UV)
```

#### Parameters

`UV` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

