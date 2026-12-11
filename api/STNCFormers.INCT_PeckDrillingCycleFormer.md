# <a id="STNCFormers_INCT_PeckDrillingCycleFormer"></a> Interface INCT\_PeckDrillingCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EFE918E8-7510-43D5-BB26-0181B543F09E")]
public interface INCT_PeckDrillingCycleFormer : INCT_DrillingCycleFormer
```

#### Implements

[INCT\_DrillingCycleFormer](STNCFormers.INCT\_DrillingCycleFormer.md)

## Properties

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCDCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCDCAxisIndexes](STNCFormers.TNCDCAxisIndexes.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_BottomPoint"></a> BottomPoint

```csharp
TNC3DPoint BottomPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Clearance"></a> Clearance

```csharp
double Clearance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_ClearanceType"></a> ClearanceType

```csharp
TNCClearanceType ClearanceType { get; set; }
```

#### Property Value

 [TNCClearanceType](STNCFormers.TNCClearanceType.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Count"></a> Count

```csharp
int Count { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Degression"></a> Degression

```csharp
double Degression { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_DegressionType"></a> DegressionType

```csharp
TNCDegressionType DegressionType { get; set; }
```

#### Property Value

 [TNCDegressionType](STNCFormers.TNCDegressionType.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_DepthOfCut"></a> DepthOfCut

```csharp
double DepthOfCut { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_FullReturn"></a> FullReturn

```csharp
bool FullReturn { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_FullReturnStep"></a> FullReturnStep

```csharp
int FullReturnStep { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_HoleCenter"></a> HoleCenter

```csharp
TNC3DPoint HoleCenter { get; set; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_HoleCenterMode"></a> HoleCenterMode

```csharp
bool HoleCenterMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_MinDepthOfCut"></a> MinDepthOfCut

```csharp
double MinDepthOfCut { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_NextHole"></a> NextHole

```csharp
TNC3DPoint NextHole { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_RapidLevel"></a> RapidLevel

```csharp
double RapidLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_RapidPoint"></a> RapidPoint

```csharp
TNC3DPoint RapidPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_Retraction"></a> Retraction

```csharp
double Retraction { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_RetractionCount"></a> RetractionCount

```csharp
int RetractionCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_RetractionType"></a> RetractionType

```csharp
TNCRetractionType RetractionType { get; set; }
```

#### Property Value

 [TNCRetractionType](STNCFormers.TNCRetractionType.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_SameLastSteps"></a> SameLastSteps

```csharp
int SameLastSteps { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_StartLevel"></a> StartLevel

```csharp
double StartLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_StartLevelType"></a> StartLevelType

```csharp
TNCStartLevelType StartLevelType { get; set; }
```

#### Property Value

 [TNCStartLevelType](STNCFormers.TNCStartLevelType.md)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_TopPoint"></a> TopPoint

```csharp
TNC3DPoint TopPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

## Methods

### <a id="STNCFormers_INCT_PeckDrillingCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

