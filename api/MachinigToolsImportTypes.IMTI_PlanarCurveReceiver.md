# <a id="MachinigToolsImportTypes_IMTI_PlanarCurveReceiver"></a> Interface IMTI\_PlanarCurveReceiver

Namespace: [MachinigToolsImportTypes](MachinigToolsImportTypes.md)  
Assembly: MachinigToolsImportTypes.dll  

```csharp
[Guid("86434735-96D5-48FF-8347-83B9B4B9FF82")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IMTI_PlanarCurveReceiver
```

## Methods

### <a id="MachinigToolsImportTypes_IMTI_PlanarCurveReceiver_ArcTo_STTypes_TST2DPoint_STTypes_TST2DPoint_System_Double_"></a> ArcTo\(TST2DPoint, TST2DPoint, double\)

```csharp
void ArcTo(TST2DPoint pc, TST2DPoint p, double R)
```

#### Parameters

`pc` [TST2DPoint](STTypes.TST2DPoint.md)

`p` [TST2DPoint](STTypes.TST2DPoint.md)

`R` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="MachinigToolsImportTypes_IMTI_PlanarCurveReceiver_CutTo_STTypes_TST2DPoint_"></a> CutTo\(TST2DPoint\)

```csharp
void CutTo(TST2DPoint p)
```

#### Parameters

`p` [TST2DPoint](STTypes.TST2DPoint.md)

### <a id="MachinigToolsImportTypes_IMTI_PlanarCurveReceiver_SetSpanType_MachinigToolsImportTypes_TMTI_CurveSpanType_"></a> SetSpanType\(TMTI\_CurveSpanType\)

```csharp
void SetSpanType(TMTI_CurveSpanType Value)
```

#### Parameters

`Value` [TMTI\_CurveSpanType](MachinigToolsImportTypes.TMTI\_CurveSpanType.md)

### <a id="MachinigToolsImportTypes_IMTI_PlanarCurveReceiver_StartCurve_STTypes_TST2DPoint_"></a> StartCurve\(TST2DPoint\)

```csharp
void StartCurve(TST2DPoint p)
```

#### Parameters

`p` [TST2DPoint](STTypes.TST2DPoint.md)

