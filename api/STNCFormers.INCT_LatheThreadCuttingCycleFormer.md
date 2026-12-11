# <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer"></a> Interface INCT\_LatheThreadCuttingCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[Guid("7A8B9B51-8363-4E3D-B21D-B6AF50DACBD2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_LatheThreadCuttingCycleFormer
```

## Properties

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCLCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCLCAxisIndexes](STNCFormers.TNCLCAxisIndexes.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ChamferAngle"></a> ChamferAngle

```csharp
double ChamferAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ChamferLength"></a> ChamferLength

```csharp
double ChamferLength { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_DepthIsEqual"></a> DepthIsEqual

```csharp
bool DepthIsEqual { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_Direction"></a> Direction

```csharp
TNCThreadCuttingDirection Direction { get; set; }
```

#### Property Value

 [TNCThreadCuttingDirection](STNCFormers.TNCThreadCuttingDirection.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_EndPoint"></a> EndPoint

```csharp
TNC2DPoint EndPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_FinishPassCount"></a> FinishPassCount

```csharp
int FinishPassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_FinishPassDepth"></a> FinishPassDepth

```csharp
double FinishPassDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_FirstCutDepth"></a> FirstCutDepth

```csharp
double FirstCutDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_InclinationAngle"></a> InclinationAngle

```csharp
double InclinationAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_IsPassCountDefined"></a> IsPassCountDefined

```csharp
bool IsPassCountDefined { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_MinCutDepth"></a> MinCutDepth

```csharp
double MinCutDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_PlungeAngle"></a> PlungeAngle

```csharp
double PlungeAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_RetractionPath"></a> RetractionPath

```csharp
double RetractionPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_RoughPassCount"></a> RoughPassCount

```csharp
int RoughPassCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_RunInPath"></a> RunInPath

```csharp
double RunInPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_RunOutPath"></a> RunOutPath

```csharp
double RunOutPath { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_SequenceType"></a> SequenceType

```csharp
TNCThreadSequenceType SequenceType { get; set; }
```

#### Property Value

 [TNCThreadSequenceType](STNCFormers.TNCThreadSequenceType.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_StartPoint"></a> StartPoint

```csharp
TNC2DPoint StartPoint { get; set; }
```

#### Property Value

 [TNC2DPoint](STNCFormers.TNC2DPoint.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_TaperDist"></a> TaperDist

```csharp
double TaperDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadAngle"></a> ThreadAngle

```csharp
double ThreadAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadDepth"></a> ThreadDepth

```csharp
double ThreadDepth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadOrientation"></a> ThreadOrientation

```csharp
TNCThreadOrientation ThreadOrientation { get; set; }
```

#### Property Value

 [TNCThreadOrientation](STNCInterpreter.TNCThreadOrientation.md)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadStartAngle"></a> ThreadStartAngle

```csharp
double ThreadStartAngle { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadStartCount"></a> ThreadStartCount

```csharp
int ThreadStartCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_ThreadStep"></a> ThreadStep

```csharp
double ThreadStep { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="STNCFormers_INCT_LatheThreadCuttingCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

