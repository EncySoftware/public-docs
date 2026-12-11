# <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2"></a> Interface INCT\_LatheThreadCuttingCycleFormer2

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("66926607-8673-4969-B588-DB0CCC46BE22")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheThreadCuttingCycleFormer2 : INCT_LatheThreadCuttingCycleFormer
```

#### Implements

[INCT\_LatheThreadCuttingCycleFormer](STNCFormers.INCT\_LatheThreadCuttingCycleFormer.md)

## Properties

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_Approach"></a> Approach

```csharp
TNCThreadApproach Approach { get; set; }
```

#### Property Value

 [TNCThreadApproach](STNCFormers.TNCThreadApproach.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_AxisIndexes"></a> AxisIndexes

```csharp
TNCLCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCLCAxisIndexes](STNCFormers.TNCLCAxisIndexes.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ChamferAngle"></a> ChamferAngle

```csharp
double ChamferAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ChamferLength"></a> ChamferLength

```csharp
double ChamferLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_DepthIsEqual"></a> DepthIsEqual

```csharp
bool DepthIsEqual { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_Direction"></a> Direction

```csharp
TNCThreadCuttingDirection Direction { get; set; }
```

#### Property Value

 [TNCThreadCuttingDirection](STNCFormers.TNCThreadCuttingDirection.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_EndPoint"></a> EndPoint

```csharp
TNC2DPoint EndPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_FinishPassCount"></a> FinishPassCount

```csharp
int FinishPassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_FinishPassDepth"></a> FinishPassDepth

```csharp
double FinishPassDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_FirstCutDepth"></a> FirstCutDepth

```csharp
double FirstCutDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_InclinationAngle"></a> InclinationAngle

```csharp
double InclinationAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_IsPassCountDefined"></a> IsPassCountDefined

```csharp
bool IsPassCountDefined { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_MinCutDepth"></a> MinCutDepth

```csharp
double MinCutDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_PlungeAngle"></a> PlungeAngle

```csharp
double PlungeAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_RetractionPath"></a> RetractionPath

```csharp
double RetractionPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_RoughPassCount"></a> RoughPassCount

```csharp
int RoughPassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_RunInPath"></a> RunInPath

```csharp
double RunInPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_RunOutPath"></a> RunOutPath

```csharp
double RunOutPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_SequenceType"></a> SequenceType

```csharp
TNCThreadSequenceType SequenceType { get; set; }
```

#### Property Value

 [TNCThreadSequenceType](STNCFormers.TNCThreadSequenceType.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_SignLongitudinal"></a> SignLongitudinal

```csharp
int SignLongitudinal { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_SignTransverse"></a> SignTransverse

```csharp
int SignTransverse { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_StartPoint"></a> StartPoint

```csharp
TNC2DPoint StartPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_TaperDist"></a> TaperDist

```csharp
double TaperDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadAngle"></a> ThreadAngle

```csharp
double ThreadAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadDepth"></a> ThreadDepth

```csharp
double ThreadDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadOrientation"></a> ThreadOrientation

```csharp
TNCThreadOrientation ThreadOrientation { get; set; }
```

#### Property Value

 [TNCThreadOrientation](STNCInterpreter.TNCThreadOrientation.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadStartAngle"></a> ThreadStartAngle

```csharp
double ThreadStartAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadStartCount"></a> ThreadStartCount

```csharp
int ThreadStartCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_ThreadStep"></a> ThreadStep

```csharp
double ThreadStep { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer2_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

