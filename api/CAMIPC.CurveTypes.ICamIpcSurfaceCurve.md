# <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve"></a> Interface ICamIpcSurfaceCurve

Namespace: [CAMIPC.CurveTypes](CAMIPC.CurveTypes.md)  
Assembly: CAMIPC.CurveTypes.dll  

```csharp
[Guid("D75C9D82-2DD5-46AA-93FB-444747339043")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcSurfaceCurve
```

## Properties

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_EndNormal"></a> EndNormal

```csharp
TST3DPoint EndNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_EndTangent"></a> EndTangent

```csharp
TST3DPoint EndTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_StartNormal"></a> StartNormal

```csharp
TST3DPoint StartNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_StartTangent"></a> StartTangent

```csharp
TST3DPoint StartTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_TMax"></a> TMax

```csharp
double TMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_TMin"></a> TMin

```csharp
double TMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_CurveTypes_ICamIpcSurfaceCurve_SaveToReceiver_CAMIPC_CurveTypes_ICamIpcAbstractCurveReceiver_System_Double_System_Double_System_Double_"></a> SaveToReceiver\(ICamIpcAbstractCurveReceiver, double, double, double\)

```csharp
void SaveToReceiver(ICamIpcAbstractCurveReceiver Receiver, double TMin, double TMax, double Tolerance)
```

#### Parameters

`Receiver` [ICamIpcAbstractCurveReceiver](CAMIPC.CurveTypes.ICamIpcAbstractCurveReceiver.md)

`TMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

