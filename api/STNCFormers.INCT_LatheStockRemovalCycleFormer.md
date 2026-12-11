# <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer"></a> Interface INCT\_LatheStockRemovalCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C17D2670-AD42-4AAD-971D-B746FE652D17")]
public interface INCT_LatheStockRemovalCycleFormer
```

## Properties

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_AxialStock"></a> AxialStock

```csharp
double AxialStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCLCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCLCAxisIndexes](STNCFormers.TNCLCAxisIndexes.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_DoReliefcutsInReverseOrder"></a> DoReliefcutsInReverseOrder

```csharp
bool DoReliefcutsInReverseOrder { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_EachReliefcutSeparately"></a> EachReliefcutSeparately

```csharp
bool EachReliefcutSeparately { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_LengthChipBreaking"></a> LengthChipBreaking

```csharp
double LengthChipBreaking { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MachiningDirection"></a> MachiningDirection

```csharp
TNCLatheMachiningDirection MachiningDirection { get; set; }
```

#### Property Value

 [TNCLatheMachiningDirection](STNCFormers.TNCLatheMachiningDirection.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MachiningProcessing"></a> MachiningProcessing

```csharp
TNCMachiningProcessing MachiningProcessing { get; set; }
```

#### Property Value

 [TNCMachiningProcessing](STNCFormers.TNCMachiningProcessing.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MachiningStyle"></a> MachiningStyle

```csharp
TNCLatheMachiningStyle MachiningStyle { get; set; }
```

#### Property Value

 [TNCLatheMachiningStyle](STNCFormers.TNCLatheMachiningStyle.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MachiningType"></a> MachiningType

```csharp
TNCLatheMachiningType MachiningType { get; set; }
```

#### Property Value

 [TNCLatheMachiningType](STNCFormers.TNCLatheMachiningType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_NCProgram"></a> NCProgram

```csharp
INCT_Program NCProgram { get; set; }
```

#### Property Value

 [INCT\_Program](STNCInterpreter.INCT_Program.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_Overlap"></a> Overlap

```csharp
bool Overlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_ProfileStock"></a> ProfileStock

```csharp
double ProfileStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_RadialStock"></a> RadialStock

```csharp
double RadialStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_RecalcContourGeometry"></a> RecalcContourGeometry

```csharp
bool RecalcContourGeometry { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_SignLongitudinal"></a> SignLongitudinal

```csharp
int SignLongitudinal { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_SignTransverse"></a> SignTransverse

```csharp
int SignTransverse { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_StartPoint"></a> StartPoint

```csharp
TNC2DPoint StartPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_StartPointMode"></a> StartPointMode

```csharp
TNCLatheStartPointMode StartPointMode { get; set; }
```

#### Property Value

 [TNCLatheStartPointMode](STNCFormers.TNCLatheStartPointMode.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_Step"></a> Step

```csharp
double Step { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_StepType"></a> StepType

```csharp
TNCLatheStepType StepType { get; set; }
```

#### Property Value

 [TNCLatheStepType](STNCFormers.TNCLatheStepType.md)

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_UseContourFeedrate"></a> UseContourFeedrate

```csharp
bool UseContourFeedrate { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="STNCFormers_INCT_LatheStockRemovalCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

