# <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents"></a> Interface INCT\_LatheThreadCuttingCycleEvents

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("3F4C4129-F4A6-423A-B698-96D6B64FFF9A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheThreadCuttingCycleEvents
```

## Methods

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents_OnCalcBaseDepth_System_Double__"></a> OnCalcBaseDepth\(ref double\)

```csharp
void OnCalcBaseDepth(ref double BaseDepth)
```

#### Parameters

`BaseDepth` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents_OnCalcCount_System_Int32__"></a> OnCalcCount\(ref int\)

```csharp
void OnCalcCount(ref int Count)
```

#### Parameters

`Count` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents_OnCalcNextDepth_System_Int32_System_Double__"></a> OnCalcNextDepth\(int, ref double\)

```csharp
void OnCalcNextDepth(int Iteration, ref double Depth)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Depth` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents_OnCalcPoint_System_Int32_STNCFormers_TNC2DPoint__"></a> OnCalcPoint\(int, ref TNC2DPoint\)

```csharp
void OnCalcPoint(int Iteration, ref TNC2DPoint Point)
```

#### Parameters

`Iteration` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Point` [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleEvents_OnThread_STNCInterpreter_TNCThreadOrientation_STNCInterpreter_TNCThreadLeadType_System_Double_System_Double_System_Boolean__"></a> OnThread\(TNCThreadOrientation, TNCThreadLeadType, double, double, ref bool\)

```csharp
void OnThread(TNCThreadOrientation Orient, TNCThreadLeadType LeadType, double Step, double StartAngle, ref bool Handled)
```

#### Parameters

`Orient` [TNCThreadOrientation](STNCInterpreter.TNCThreadOrientation.md)

`LeadType` [TNCThreadLeadType](STNCInterpreter.TNCThreadLeadType.md)

`Step` [double](https://learn.microsoft.com/dotnet/api/system.double)

`StartAngle` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Handled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

