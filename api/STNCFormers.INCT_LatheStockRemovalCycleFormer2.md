# <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2"></a> Interface INCT\_LatheStockRemovalCycleFormer2

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B92241EA-20F6-4CC0-B13F-56372C904B2D")]
public interface INCT_LatheStockRemovalCycleFormer2 : INCT_LatheStockRemovalCycleFormer
```

#### Implements

[INCT\_LatheStockRemovalCycleFormer](STNCFormers.INCT\_LatheStockRemovalCycleFormer.md)

## Properties

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_AxialStock"></a> AxialStock

```csharp
double AxialStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_AxialStockDependsOnContour"></a> AxialStockDependsOnContour

```csharp
bool AxialStockDependsOnContour { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_AxisIndexes"></a> AxisIndexes

```csharp
TNCLCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCLCAxisIndexes](STNCFormers.TNCLCAxisIndexes.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_ContourEndPoint"></a> ContourEndPoint

```csharp
TNC2DPoint ContourEndPoint { get; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_ContourStartPoint"></a> ContourStartPoint

```csharp
TNC2DPoint ContourStartPoint { get; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Count"></a> Count

```csharp
int Count { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_CutDepthCalcMethod"></a> CutDepthCalcMethod

```csharp
TNCCutDepthCalcMethod CutDepthCalcMethod { get; set; }
```

#### Property Value

 [TNCCutDepthCalcMethod](STNCFormers.TNCCutDepthCalcMethod.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_DoReliefcutsInReverseOrder"></a> DoReliefcutsInReverseOrder

```csharp
bool DoReliefcutsInReverseOrder { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_EachReliefcutSeparately"></a> EachReliefcutSeparately

```csharp
bool EachReliefcutSeparately { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_LengthChipBreaking"></a> LengthChipBreaking

```csharp
double LengthChipBreaking { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MachiningDirection"></a> MachiningDirection

```csharp
TNCLatheMachiningDirection MachiningDirection { get; set; }
```

#### Property Value

 [TNCLatheMachiningDirection](STNCFormers.TNCLatheMachiningDirection.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MachiningProcessing"></a> MachiningProcessing

```csharp
TNCMachiningProcessing MachiningProcessing { get; set; }
```

#### Property Value

 [TNCMachiningProcessing](STNCFormers.TNCMachiningProcessing.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MachiningStyle"></a> MachiningStyle

```csharp
TNCLatheMachiningStyle MachiningStyle { get; set; }
```

#### Property Value

 [TNCLatheMachiningStyle](STNCFormers.TNCLatheMachiningStyle.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MachiningType"></a> MachiningType

```csharp
TNCLatheMachiningType MachiningType { get; set; }
```

#### Property Value

 [TNCLatheMachiningType](STNCFormers.TNCLatheMachiningType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_NCProgram"></a> NCProgram

```csharp
INCT_Program NCProgram { get; set; }
```

#### Property Value

 [INCT\_Program](STNCInterpreter.INCT_Program.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Offset"></a> Offset

```csharp
double Offset { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Overlap"></a> Overlap

```csharp
bool Overlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_PassReturnMethod"></a> PassReturnMethod

```csharp
TNCPassReturnMethod PassReturnMethod { get; set; }
```

#### Property Value

 [TNCPassReturnMethod](STNCFormers.TNCPassReturnMethod.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_ProfileStock"></a> ProfileStock

```csharp
double ProfileStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_RadialStock"></a> RadialStock

```csharp
double RadialStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_RecalcContourGeometry"></a> RecalcContourGeometry

```csharp
bool RecalcContourGeometry { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_SignLongitudinal"></a> SignLongitudinal

```csharp
int SignLongitudinal { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_SignTransverse"></a> SignTransverse

```csharp
int SignTransverse { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_StartPoint"></a> StartPoint

```csharp
TNC2DPoint StartPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_StartPointContainsSafeDist"></a> StartPointContainsSafeDist

```csharp
bool StartPointContainsSafeDist { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_StartPointMode"></a> StartPointMode

```csharp
TNCLatheStartPointMode StartPointMode { get; set; }
```

#### Property Value

 [TNCLatheStartPointMode](STNCFormers.TNCLatheStartPointMode.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_Step"></a> Step

```csharp
double Step { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_StepType"></a> StepType

```csharp
TNCLatheStepType StepType { get; set; }
```

#### Property Value

 [TNCLatheStepType](STNCFormers.TNCLatheStepType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_UseContourFeedrate"></a> UseContourFeedrate

```csharp
bool UseContourFeedrate { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer2_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

