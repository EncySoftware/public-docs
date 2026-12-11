# <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents2"></a> Interface INCT\_LatheStockRemovalCycleEvents2

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("C46C3444-DD93-4D62-A1E1-D81637D37775")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheStockRemovalCycleEvents2 : INCT_LatheStockRemovalCycleEvents
```

#### Implements

[INCT\_LatheStockRemovalCycleEvents](STNCFormers.INCT\_LatheStockRemovalCycleEvents.md)

## Methods

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents2_OnCalcContourGeometry"></a> OnCalcContourGeometry\(\)

```csharp
void OnCalcContourGeometry()
```

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents2_OnCalcNextPoint_System_Int32_STNCFormers_TNCLSRPointType_STNCFormers_TNC2DPoint__"></a> OnCalcNextPoint\(int, TNCLSRPointType, ref TNC2DPoint\)

```csharp
void OnCalcNextPoint(int Iteration, TNCLSRPointType PointType, ref TNC2DPoint Point)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PointType` [TNCLSRPointType](STNCFormers.TNCLSRPointType.md)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleEvents2_OnCalcNextStep_System_Int32_STNCFormers_TNCLSRPointType_System_Double__System_Double__"></a> OnCalcNextStep\(int, TNCLSRPointType, ref double, ref double\)

```csharp
void OnCalcNextStep(int Iteration, TNCLSRPointType PointType, ref double Step, ref double Offset)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`PointType` [TNCLSRPointType](STNCFormers.TNCLSRPointType.md)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Offset` [double](https://learn.microsoft.com/dotnet/api/system.double)

