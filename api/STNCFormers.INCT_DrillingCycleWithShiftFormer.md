# <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer"></a> Interface INCT\_DrillingCycleWithShiftFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5E1AA5AD-10A7-4433-9F05-A2F86E8AE0F4")]
public interface INCT_DrillingCycleWithShiftFormer : INCT_DrillingCycleFormer
```

#### Implements

[INCT\_DrillingCycleFormer](STNCFormers.INCT\_DrillingCycleFormer.md)

## Properties

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCDCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCDCAxisIndexes](STNCFormers.TNCDCAxisIndexes.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_BottomPoint"></a> BottomPoint

```csharp
TNC3DPoint BottomPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_Count"></a> Count

```csharp
int Count { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_HoleCenter"></a> HoleCenter

```csharp
TNC3DPoint HoleCenter { get; set; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_HoleCenterMode"></a> HoleCenterMode

```csharp
bool HoleCenterMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_NextHole"></a> NextHole

```csharp
TNC3DPoint NextHole { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_RapidLevel"></a> RapidLevel

```csharp
double RapidLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_RapidPoint"></a> RapidPoint

```csharp
TNC3DPoint RapidPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_ShiftBottomPoint"></a> ShiftBottomPoint

```csharp
TNC3DPoint ShiftBottomPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_ShiftNextHole"></a> ShiftNextHole

```csharp
TNC3DPoint ShiftNextHole { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_ShiftPathSet"></a> ShiftPathSet

```csharp
byte ShiftPathSet { get; set; }
```

#### Property Value

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_ShiftRapidPoint"></a> ShiftRapidPoint

```csharp
TNC3DPoint ShiftRapidPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_ShiftTopPoint"></a> ShiftTopPoint

```csharp
TNC3DPoint ShiftTopPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_TopPoint"></a> TopPoint

```csharp
TNC3DPoint TopPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

## Methods

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_SetShiftByOneAxis_System_Double_"></a> SetShiftByOneAxis\(double\)

```csharp
void SetShiftByOneAxis(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleWithShiftFormer_SetShiftBySomeAxis_STNCFormers_TNCShiftAxis_STNCFormers_TNCShiftValues_"></a> SetShiftBySomeAxis\(TNCShiftAxis, TNCShiftValues\)

```csharp
void SetShiftBySomeAxis(TNCShiftAxis Axis, TNCShiftValues Values)
```

#### Parameters

`Axis` [TNCShiftAxis](STNCFormers.TNCShiftAxis.md)

`Values` [TNCShiftValues](STNCFormers.TNCShiftValues.md)

