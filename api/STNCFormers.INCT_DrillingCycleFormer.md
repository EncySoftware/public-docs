# <a id="STNCFormers_INCT_DrillingCycleFormer"></a> Interface INCT\_DrillingCycleFormer

Namespace: [STNCFormers](STNCFormers.md)  
Assembly: STNCFormers.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("139E2F32-CB06-4259-BF79-6024100E7B07")]
public interface INCT_DrillingCycleFormer
```

## Properties

### <a id="STNCFormers_INCT_DrillingCycleFormer_AxisIndexes"></a> AxisIndexes

```csharp
TNCDCAxisIndexes AxisIndexes { get; set; }
```

#### Property Value

 [TNCDCAxisIndexes](STNCFormers.TNCDCAxisIndexes.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_BottomLevel"></a> BottomLevel

```csharp
double BottomLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleFormer_BottomPoint"></a> BottomPoint

```csharp
TNC3DPoint BottomPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_Count"></a> Count

```csharp
int Count { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCFormers_INCT_DrillingCycleFormer_Events"></a> Events

```csharp
object Events { get; set; }
```

#### Property Value

 [object](https://learn.microsoft.com/dotnet/api/system.object)

### <a id="STNCFormers_INCT_DrillingCycleFormer_Feedrate"></a> Feedrate

```csharp
double Feedrate { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleFormer_HoleCenter"></a> HoleCenter

```csharp
TNC3DPoint HoleCenter { get; set; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_HoleCenterMode"></a> HoleCenterMode

```csharp
bool HoleCenterMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_DrillingCycleFormer_MPM"></a> MPM

```csharp
bool MPM { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STNCFormers_INCT_DrillingCycleFormer_NextHole"></a> NextHole

```csharp
TNC3DPoint NextHole { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_Plane"></a> Plane

```csharp
TNCPlaneType Plane { get; set; }
```

#### Property Value

 [TNCPlaneType](STNCInterpreter.TNCPlaneType.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_RapidLevel"></a> RapidLevel

```csharp
double RapidLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleFormer_RapidPoint"></a> RapidPoint

```csharp
TNC3DPoint RapidPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

### <a id="STNCFormers_INCT_DrillingCycleFormer_TopLevel"></a> TopLevel

```csharp
double TopLevel { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STNCFormers_INCT_DrillingCycleFormer_TopPoint"></a> TopPoint

```csharp
TNC3DPoint TopPoint { get; }
```

#### Property Value

 [TNC3DPoint](STNCInterpreter.TNC3DPoint.md)

## Methods

### <a id="STNCFormers_INCT_DrillingCycleFormer_MakeWorkpath"></a> MakeWorkpath\(\)

```csharp
void MakeWorkpath()
```

