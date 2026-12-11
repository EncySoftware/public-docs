# <a id="CAMAPI_CurveTypes_ICamApiCurveArcsReceiver"></a> Interface ICamApiCurveArcsReceiver

Namespace: [CAMAPI.CurveTypes](CAMAPI.CurveTypes.md)  
Assembly: CAMAPI.CurveTypes.dll  

```csharp
[Guid("B0493773-456A-4ABB-B590-11BC8D968382")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiCurveArcsReceiver
```

## Methods

### <a id="CAMAPI_CurveTypes_ICamApiCurveArcsReceiver_AddCircle_STTypes_TST3DPoint_System_Double_"></a> AddCircle\(TST3DPoint, double\)

```csharp
void AddCircle(TST3DPoint pc, double R)
```

#### Parameters

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiCurveArcsReceiver_ArcTo3D_STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_"></a> ArcTo3D\(TST3DPoint, TST3DPoint, double\)

```csharp
void ArcTo3D(TST3DPoint pc, TST3DPoint ep, double R)
```

#### Parameters

`pc` [TST3DPoint](STTypes.TST3DPoint.md)

`ep` [TST3DPoint](STTypes.TST3DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

