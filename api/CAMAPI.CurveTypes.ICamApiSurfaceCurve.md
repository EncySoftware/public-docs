# <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve"></a> Interface ICamApiSurfaceCurve

Namespace: [CAMAPI.CurveTypes](CAMAPI.CurveTypes.md)  
Assembly: CAMAPI.CurveTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("84C8BCF2-34A7-4BB9-9EAD-0065932A13D5")]
public interface ICamApiSurfaceCurve
```

## Properties

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_EndNormal"></a> EndNormal

```csharp
TST3DPoint EndNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_EndPoint"></a> EndPoint

```csharp
TST3DPoint EndPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_EndTangent"></a> EndTangent

```csharp
TST3DPoint EndTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_StartNormal"></a> StartNormal

```csharp
TST3DPoint StartNormal { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_StartPoint"></a> StartPoint

```csharp
TST3DPoint StartPoint { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_StartTangent"></a> StartTangent

```csharp
TST3DPoint StartTangent { get; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_TMax"></a> TMax

```csharp
double TMax { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_TMin"></a> TMin

```csharp
double TMin { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_CurveTypes_ICamApiSurfaceCurve_SaveToReceiver_CAMAPI_CurveTypes_ICamApiAbstractCurveReceiver_System_Double_System_Double_System_Double_"></a> SaveToReceiver\(ICamApiAbstractCurveReceiver, double, double, double\)

```csharp
void SaveToReceiver(ICamApiAbstractCurveReceiver Receiver, double TMin, double TMax, double Tolerance)
```

#### Parameters

`Receiver` [ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)

`TMin` [double](https://learn.microsoft.com/dotnet/api/system.double)

`TMax` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Tolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

