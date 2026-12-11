# <a id="CAMAPI_SurfaceTypes_ICamApiFaceEvaluator"></a> Interface ICamApiFaceEvaluator

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[Guid("E7FA02F8-ACD1-4EF8-A28E-33DFB714C4E6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFaceEvaluator
```

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiFaceEvaluator_FindNearestPoint_STTypes_TST3DPoint_System_Double_STTypes_TST2DPoint__"></a> FindNearestPoint\(TST3DPoint, double, out TST2DPoint\)

```csharp
bool FindNearestPoint(TST3DPoint Point, double Tol, out TST2DPoint UV)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

`Tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`UV` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiFaceEvaluator_GetNormalAt_STTypes_TST2DPoint_"></a> GetNormalAt\(TST2DPoint\)

```csharp
TST3DPoint GetNormalAt(TST2DPoint UV)
```

#### Parameters

`UV` [TST2DPoint](STTypes.TST2DPoint.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

