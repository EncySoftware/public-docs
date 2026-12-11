# <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents3"></a> Interface INCT\_LatheStockRemovalCycleEvents3

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("6643E969-3081-4CDB-9759-3ED96D84FFBD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheStockRemovalCycleEvents3 : INCT_LatheStockRemovalCycleEvents2, INCT_LatheStockRemovalCycleEvents
```

#### Implements

[INCT\_LatheStockRemovalCycleEvents2](STNCFormers.INCT\_LatheStockRemovalCycleEvents2.md), 
[INCT\_LatheStockRemovalCycleEvents](STNCFormers.INCT\_LatheStockRemovalCycleEvents.md)

## Methods

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents3_OnCalcContourGeometry"></a> OnCalcContourGeometry\(\)

```csharp
void OnCalcContourGeometry()
```

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents3_OnCalcNextPoint_System_Int32_STNCFormers_TNCLSRPointType_STNCFormers_TNC2DPoint__"></a> OnCalcNextPoint\(int, TNCLSRPointType, ref TNC2DPoint\)

```csharp
void OnCalcNextPoint(int Iteration, TNCLSRPointType PointType, ref TNC2DPoint Point)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PointType` [TNCLSRPointType](STNCFormers.TNCLSRPointType.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents3_OnCalcNextStep_System_Int32_STNCFormers_TNCLSRPointType_System_Double__System_Double__"></a> OnCalcNextStep\(int, TNCLSRPointType, ref double, ref double\)

```csharp
void OnCalcNextStep(int Iteration, TNCLSRPointType PointType, ref double Step, ref double Offset)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PointType` [TNCLSRPointType](STNCFormers.TNCLSRPointType.md)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents3_OnCalcSafeCut_STNCFormers_TNC2DPoint__"></a> OnCalcSafeCut\(ref TNC2DPoint\)

```csharp
void OnCalcSafeCut(ref TNC2DPoint Point)
```

#### Parameters

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

